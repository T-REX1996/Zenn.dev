---
title: "PodのIPはなぜVPCに届かないのか。VXLANで包んで運ぶ仕組みをたどる"
emoji: "📦"
type: "tech"
topics: ["kubernetes", "calico", "vxlan", "network", "googlecloud"]
published: true
---

## はじめに

前回の記事では、GCPのVM 3台にkubeadmでクラスタを組みました。今回は、そのクラスタの上で、Podの通信がどう届くのかを確かめます。

業務で触るKubernetesはマネージドのものだけなので、ネットワークの中身は見えません。自分で組んだクラスタなら、経路表やCalicoの設定まで、自分で確かめられます。

最初、私はVXLANがよく分かっていませんでした。「同じノードの中でも包むのでは？」「3台は同じVPCにいるのに、なぜ封筒が要るのか」と迷いました。この記事は、その迷いを順にほどく流れで書きます。

:::message
学習用のクラスタで確かめた内容です。`tcpdump` で、包まれたパケットを実際に見ることは、まだしていません。
:::

## 検証した構成

前回の記事と同じ構成です。Kubernetes v1.37.3、Calico v3.33.1を使い、Google CloudのVM（e2-medium）3台で動かしました。VMは、コントロールプレーン1台とworker 2台で、worker 2台は同じサブネットにあります。

![Google Cloudの構成図。手元のPCからIAP経由でVPC内のVM 3台にSSHし、VMから外へはCloud NATを通る。worker 2台は同じサブネットにある](/images/kubernetes-pod-network-vxlan/gcp-architecture.png)
*Google Cloudの構成。アイコンはGoogle Cloudの公式アイコン（IAPとCloud NATは分類アイコン）*

![Kubernetesクラスタの構成図。コントロールプレーンと2台のworkerがあり、worker間のPodの通信はVXLANで包んで運ぶ](/images/kubernetes-pod-network-vxlan/k8s-cluster.png)
*クラスタの構成（主な部品のみ）。アイコンはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

## Kubernetesのネットワークの約束

Kubernetesのドキュメントでは、Podのネットワークについて、次のように説明されています。

- 各Podは、クラスタの中で重複しない、自分のIPアドレスを持つ
- Podは、同じノードでも別のノードでも、プロキシやNAT（アドレス変換）を使わずに、ほかのPodと通信できる

この約束を実際に作るのが、CNIというプラグインです。今回は Calico を使いました。

## Calicoは何をしているのか

Calicoがしていることは、大きく3つです。PodにIPを配ること、Podまでの経路を作ること、通してよい通信を決めることです。

![1台のノードの中の図。CNIとIPAMがPodにIPを配り、calico-nodeの中のFelixが経路表とiptablesなどのルールを書く。別のノードへはvxlan.calicoを通る](/images/kubernetes-pod-network-vxlan/calico-roles.png)
*1台のノードの中で、Calicoがすること（簡略図）。Podのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

### PodにIPを配る

IPアドレスを配るのは、CalicoのIPAMプラグインです。Calicoは、IPの範囲（IPプール）を小さなブロックに分け、ブロックをノードに結び付けます。ブロックの大きさは、既定で `/26`（64個）です。今回も `blockSize: 26` を指定していて、3台のノードには、重ならない `/26` が1つずつ割り当てられていました。

### 経路を作る

各ノードで動く `calico-node` の中に、Felixという部品があります。Felixは、そのノードのPodに届くための経路や、通信を制限するルールを、Linuxに書き込みます。

ノードで経路表を見るコマンドは、次のとおりです。

```bash
ip route | grep -E "192\.168|cali|blackhole"
```

出力には、3種類の行がありました。

- 別のノードの `/26` 宛てで、`vxlan.calico` を通る経路（`vxlan.calico` は、このあとの章で説明します）
- 自分のノードの `/26` 宛てで、`blackhole` の経路
- 自分のノードのPodごとに、`cali…` という仮想ケーブルを通る経路

`blackhole` は、自分の範囲の中で、実在しないPodのIP宛ての通信を捨てる役割だと考えています。この理解は、確認していません。

### 通してよい通信を決める

KubernetesのNetworkPolicyは、対応するCNIがあって初めて働きます。Calicoは、これをiptablesなどのLinuxの仕組みで実現します。何もポリシーを適用していないPodは、すべての通信が許可されます。今回のクラスタでは、まだ設定していません。

### クラスタで動いていた部品

| 部品 | 役割 |
|---|---|
| `calico-node` | 各ノードで動き、経路やルールを設定する |
| `calico-typha` | データストアとFelixの間に入り、負荷を減らす |
| `calico-kube-controllers` | Kubernetesの状態を見て、必要な処理をする |
| `tigera-operator` | 導入と管理をする。設定を直すと、実際の状態に反映された |

Calicoには、経路をBGPで配るBIRDという部品もあります。今回のVXLANの構成で、BIRDがどう使われるかは、確認していません。

## PodのIPは、VPCには見えない

今回のクラスタには、2種類のIPアドレスがあります。

- ノード（VM）のIP：Google CloudのVPCが知っている
- PodのIP：Calicoが配る。`kubeadm init` で指定した `192.168.0.0/16` の範囲

私は、VPCにPod用の範囲を登録していません。そのため、VPCが知っているのは、ノードのIPだけです。PodのIP宛てのパケットをそのままVPCに出しても、VPCは行き先が分かりません。

Calicoのドキュメントも、ワークロード（Pod）のIPを経路にできないネットワークでは、パケットを包んで運ぶ必要があると説明しています。

## VXLANで包んで運ぶ

そこで、Pod同士の通信を、ノードのIP宛ての封筒に入れて運びます。この方式の1つが、VXLANです。図では、手紙がPod同士のパケット、封筒がそれを包んだものです。

![VXLANの図。worker-1のPod Aから出た手紙が、vxlan.calicoで封筒に入り、VPCを通ってworker-2のvxlan.calicoで開かれ、Pod Bに届く](/images/kubernetes-pod-network-vxlan/vxlan-packet.png)
*封筒の中身はPod同士のIP、外側はノード同士のIP。Podのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）。封筒と手紙の絵は、この図のために描いたもので、公式アイコンではありません*

別のノードのPodに届くまでの流れは、次の4つです。

1. Podが、相手のPodのIP宛てに送る。仮想のケーブル（`cali…`）で、ノードに出る
2. ノードが経路表を見て、相手のPodがあるノードを知り、`vxlan.calico` で封筒を付ける
3. VPCは、外側のノードのIPだけを見て運ぶ
4. 受け取ったノードが封筒を開け、宛先のPodに渡す。返事は逆向きに、同じ仕組みで届く

VXLANのUDPの宛先ポートは、RFC 7348で、既定で4789番とされています。Calicoの既定のポートがこの値かは、確認していません。

今回のファイアウォールは、ノード同士のTCP、UDP、ICMPを広く許可しているので、4789番を個別に許可する設定は書いていません。通信の許可範囲を絞るときは、この通信が通るかを確認する必要があります。

## VXLANをもう少し詳しく

ここまで「封筒」と呼んできたものの中身を、VXLANの仕様（RFC 7348）で確かめます。

RFC 7348は、VXLANを、レイヤー3（IP）のネットワークの上に、レイヤー2（Ethernet）のネットワークを重ねる方式だと説明しています。封筒に入るのは、Pod同士のIPパケットだけではありません。Ethernetのフレームが、まるごと中に入ります。

![VXLANで包んだパケットの構造の図。外側のEthernet、IP、UDP、VXLANのヘッダーが足され、その中に、もとのEthernetフレーム（内側のEthernet、IP、データ）が入る](/images/kubernetes-pod-network-vxlan/vxlan-frame.png)
*VXLANで包んだパケットの構造（簡略図）*

足されるのは、外側のEthernet（14バイト）、IP（20バイト）、UDP（8バイト）、VXLAN（8バイト）のヘッダーです。足し算すると、IPv4では50バイトになります。この内訳は私の計算で、合計はCalicoのMTUのドキュメントの値と一致します。

包んだり開けたりする出入り口を、RFCではVTEP（VXLAN Tunnel End Point）と呼びます。今回の構成では、各ノードの `vxlan.calico` がこの役をしていると、私は理解しています。

VXLANのヘッダーには、VNIという24ビットの番号が入ります。約1600万個の区画を作れて、VNIが違うネットワーク同士は通信できません。今回のCalicoがどのVNIを使っているかは、確認していません。

もう1つ、大事な点があります。**VXLANは、包むだけで、暗号化はしません。** RFCは、通信を守るには、IPsecのような別の仕組みを重ねる方法を挙げています。今回のクラスタでは、Pod間の通信の暗号化は設定していません。

## 同じノードの中は、包まない

最初の迷いの答えです。包むのは、別のノードのPodに送るときだけです。

![3つの通信を比べた図。同じPodのコンテナ同士はlocalhost、同じノードのPod同士はノードの中の経路表で届き、どちらも封筒なし。別のノードのPod同士はvxlanで封筒に入り、VPCを通る](/images/kubernetes-pod-network-vxlan/same-node.png)
*封筒が付くのは、別のノードに送るときだけ（簡略図）。Podのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）。封筒と手紙の絵は、この図のために描いたもので、公式アイコンではありません*

同じノードの中の通信は、VMの外に出ません。VPCが運ぶ必要がないので、包む必要もありません。「同じVPCの中にいること」と、「VPCが運ぶこと」は、別の話でした。

同じノードのPod同士が包まれない点は、仕組みからの説明で、パケットは見ていません。

別のノードのPodへの通信は、nginxのPodを2つ作って確かめました。2つは別々のノードに配置され、片方から、もう片方のPodのIPにアクセスすると、HTTP 200が返りました。

## 包み方の設定

Calicoは、すべての通信を包む、包まない、サブネットをまたぐときだけ包む、のどれかを選べます。今回は、すべての通信を包む `VXLAN` を使いました。

実は、最初は `VXLANCrossSubnet` のまま適用していました。書き換えのコマンドを実行し忘れたためです。あとから設定を直すと、`vxlanMode` が `CrossSubnet` から `Always` に変わりました。

`CrossSubnet` は、同じサブネットのノード同士では包まない設定です。今回のworker 2台は同じサブネットですが、VPCはPodのIPを知らないので、包んで運ぶ `Always` にしました。`CrossSubnet` のままで通信が通るかは、試していません。

## MTUが1410になる理由

ノードの経路表で、`vxlan.calico` を通る経路のMTUが `1410` になっていました。MTUは、一度に送れるパケットの最大の大きさです。

先ほどの構造の図のとおり、CalicoのMTUのドキュメントでは、IPv4のVXLANは50バイトのヘッダーを足すと書かれています。物理ネットワークのMTUから50を引いた値を、設定するように勧めています。Calicoは、既定でMTUを自動で検出します。

Calicoのドキュメントの表には、Google Cloudの物理MTUとして `1460` が載っています。`1460 − 50 = 1410` で、経路表の値と合います。ただし、VPC側のドキュメントでは、MTUを確認していません。

封筒を付けるぶんだけ、中身に使える大きさが小さくなる、ということです。

## おわりに

マネージドの製品を扱う中で、コンテナもネットワークも、理解に苦戦しました。
自分の理解を深めるために、図を書きながら、この記事を執筆しました。

次回は、この上にある、ServiceとIngressの通信を追います。

## 参考

- [Kubernetes: Services, Load Balancing, and Networking](https://kubernetes.io/docs/concepts/services-networking/)
- [Calico: VXLAN と IP in IP の設定](https://docs.tigera.io/calico/latest/networking/configuring/vxlan-ipip)
- [Calico: MTU の設定](https://docs.tigera.io/calico/latest/networking/configuring/mtu)
- [Calico: Component architecture](https://docs.tigera.io/calico/latest/reference/architecture/overview)
- [Calico: IP アドレスの管理](https://docs.tigera.io/calico/latest/networking/ipam/get-started-ip-addresses)
- [Calico: Calico network policy](https://docs.tigera.io/calico/latest/network-policy/get-started/calico-policy/calico-network-policy)
- [RFC 7348: Virtual eXtensible Local Area Network (VXLAN)](https://datatracker.ietf.org/doc/html/rfc7348)
- [Google Cloud: アイコン ライブラリ](https://cloud.google.com/icons)
- [Kubernetes Icons Set](https://github.com/kubernetes/community/tree/master/icons)（Apache-2.0 または CC-BY-4.0）
