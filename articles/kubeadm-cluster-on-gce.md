---
title: "GCPのVM 3台にkubeadmでKubernetesを作って、足りないものを順に理解する"
emoji: "🧩"
type: "tech"
topics: ["kubernetes", "kubeadm", "googlecloud", "calico", "terraform"]
published: false
---

## はじめに

業務で触る Kubernetes は、マネージドのものだけです。

ですが、マネージド製品の便利さの恩恵だけを受けて、技術の本質の理解を怠っているのは良くないと思いました。
そこで、クラスタを一から構築して理解することにしました。

自宅で試すなら、物理の PC やミニ PC を置く方法もあり、すごくいいと思います。
ただ、私はミニマリスト向けに、手元の物を増やさず、クラウドの VM で作ることにしました。

この記事では、Google Cloud の VM 3台に kubeadm でクラスタを作ります。
「今は何が足りないのか」を、順にたどります。

既に知っている内容も多いかと思いますが、ご了承ください。

:::message
この記事は学習目的の構成の記録です。本番向けの構成（コントロールプレーンの冗長化、etcdのバックアップ、通信の許可範囲の絞り込みなど）は扱いません。
:::

検証した環境は次のとおりです（2026年11月）。

| 項目 | 値 |
|---|---|
| OS | Ubuntu 24.04 LTS |
| VM | e2-medium（2 vCPU、メモリ約4GB）× 3 |
| Kubernetes（kubeadm / kubelet / kubectl） | v1.37.3 |
| containerd | 2.2.1（Ubuntuのパッケージ） |
| CNI | Calico v3.33.1 |

Calico の公式ドキュメントでは、v3.33 をテストしている Kubernetes の版として 1.35、1.36、1.37 が挙げられています。

---

## 全体構成

作るのは、コントロールプレーン1台とworker 2台のクラスタです。

![Google Cloudの構成図。手元のPCからIAP経由でVPC内のVM 3台にSSHし、VMから外へはCloud NATを通る](/images/kubeadm-cluster-on-gce/gcp-architecture.png)
*Google Cloudの構成。アイコンはGoogle Cloudの公式アイコン（IAPとCloud NATは分類アイコン）*

方針は「**VMを外から直接つながせない**」です。

- VMに外部IPアドレスを付けない
- SSHは **IAP（Identity-Aware Proxy）のTCP転送**を使う
- VMから外へ出る通信は **Cloud NAT** に任せる

IAPのTCP転送は、外部IPのないVMにも使えます。たとえるなら、身分を確認してから部屋まで取り次いでくれる受付です。ファイアウォールでは、IAPが使う送信元の範囲 `35.235.240.0/20` からのTCP 22を許可します。

Cloud NATを使うと、外部IPのないVMからインターネットへ接続できます（下り方向のファイアウォールのルールに従います）。外から一方的に始まる接続は受け付けません。

完成するクラスタの中身は次の図のとおりです。それぞれの部品は、このあとの章で順に作ります。

![Kubernetesクラスタの構成図。コントロールプレーンにapiserver、etcd、scheduler、controller-managerがあり、2台のworkerがAPIサーバに接続する](/images/kubeadm-cluster-on-gce/k8s-cluster.png)
*クラスタの構成（主な部品のみ）。アイコンはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

---

## VMとネットワークはTerraformで作る

手作業で作ると、作り直すときに同じ状態を再現しにくいので、Terraformで作りました。構成は「ネットワーク」と「VM」の2つに分けています。

ポイントを2つ紹介します。以下は実際に適用したコードの抜粋で、これだけでは動きません。

1つ目は、IAPからのSSHだけを許可するルールです。

```hcl
resource "google_compute_firewall" "allow_iap_ssh" {
  name      = "${var.network_name}-allow-iap-ssh"
  network   = google_compute_network.vpc.name
  direction = "INGRESS"

  source_ranges = [var.iap_source_range]
  target_tags   = [local.iap_ssh_tag]

  allow {
    protocol = "tcp"
    ports    = ["22"]
  }
}
```

2つ目は、VMに外部IPを付けない書き方です。`access_config` を**書かない**ことで表現します。

```hcl
  network_interface {
    subnetwork = var.subnetwork

    # access_config を書かない。外部 IP を付けない、という意味。
  }
```

ほかに、ノード同士の通信を許可するルールと、決まった時刻にVMを停止するスケジュールを入れました。ノード同士の許可は、構築で切り分けやすいように、最初はTCP、UDP、ICMPを広めに許可しています。

VMへは次のように接続します。

```bash
gcloud compute ssh k8s-cp-1 --zone=asia-northeast1-a --tunnel-through-iap
```

---

## 全ノードの準備

この時点のVMは、ただのUbuntuです。Kubernetesを動かすために足りないものを埋めます。

kubeadmの公式ドキュメントでは、各マシンに2GB以上のメモリ、コントロールプレーンに2 CPU以上、ノードごとに重複しないホスト名・MACアドレス・product_uuidが求められています。また、kubeletは、既定ではスワップを検出すると起動に失敗します。今回のVMには、スワップがありませんでした。

### カーネルモジュール、sysctl、containerdはなぜ必要か

おまじないにならないよう、先に理由を整理します。

- containerd：Podを動かすには、各ノードにコンテナランタイムが必要です。kubeletはCRIという窓口を通して、containerdにコンテナの起動を頼みます。cgroupドライバは、kubeletとランタイムで同じにします。systemdを使う環境では、systemdが推奨されています
- sysctl（`ip_forward`）：Linuxは、既定では、ネットワークインターフェース間でIPv4パケットを中継しません。公式ドキュメントにも同じ設定の例があります
- カーネルモジュール（`overlay`、`br_netfilter`）：公式ドキュメントでは、必須とは確認できませんでした。私は、`overlay` はコンテナイメージの層を重ねるため、`br_netfilter` はブリッジを通る通信をiptablesで扱うために設定しました。この理解は未確認で、設定しない場合に何が起きるかも試していません

以下の手順は、**3台すべて**で必要です。

### カーネルモジュール

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter
```

ファイルへの記述は「次の起動から」、`modprobe` は「今すぐ」です。両方を実行します。

### sysctl

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

今回使ったGoogle CloudのUbuntuイメージでは、`ip_forward` の設定前の値は `0` で、`60-gce-network-security.conf` というファイルで指定されていました。`sysctl --system` の出力を見ると、このファイルより後に `k8s.conf` が読み込まれ、`1` で上書きされます。**設定ファイルの名前（読み込み順）が結果に影響する**ので、出力で順番を確認するのがおすすめです。

### containerd

```bash
sudo apt-get update
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo containerd config dump | grep -n "SystemdCgroup"
```

`SystemdCgroup = true` が、cgroupドライバをsystemdにする設定です。

containerd 2.x の設定ファイルは `version = 3` の形式で、1.x とは項目の場所が異なります。古い手順をそのまま当てはめるときは注意が必要です。

### kubeadm、kubelet、kubectl

| 名前 | 役割 |
|---|---|
| kubeadm | クラスタを組み立てる道具（常駐しない） |
| kubelet | 各ノードに常駐して、Podを動かす係 |
| kubectl | クラスタを操作するコマンド |

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet=1.37.3-1.1 kubeadm=1.37.3-1.1 kubectl=1.37.3-1.1
sudo apt-mark hold kubelet kubeadm kubectl
```

3台で版をそろえ、`apt-mark hold` で意図せず上がらないように固定します。

インストール直後のkubeletは再起動を繰り返すと予想していましたが、今回の環境では `inactive (dead)`（自動起動は有効で、今は停止）でした。このあと `kubeadm init` や `kubeadm join` を実行すると起動します。

---

## kubeadm initで司令塔を作る

ここまでは、3台とも同じ作業です。**`kubeadm init` を実行した1台がコントロールプレーン**になります。VMの名前やネットワークタグだけでは、役割は決まりません。

```bash
sudo kubeadm init --kubernetes-version v1.37.3 --pod-network-cidr=192.168.0.0/16
```

:::message alert
出力の最後に表示される `kubeadm join` の行には、トークンが含まれます。ブログやチャット、Gitに貼らないようにしてください。
:::

主に次の処理が行われます。

| 処理 | 内容 |
|---|---|
| certs | 部品同士が相手を確認するための証明書を作る |
| kubeconfig | 管理者や各部品がAPIサーバに接続する設定を作る |
| control-plane / etcd | コントロールプレーンの部品を static Pod として定義する |
| mark-control-plane | このノードをコントロールプレーンとして印を付ける |
| bootstrap-token | ノードが参加するためのトークンを作る |
| addon | CoreDNS と kube-proxy を入れる |

今回のクラスタでは、コントロールプレーンのノードに `NoSchedule` の taint が付き、あとで作ったアプリのPodはworkerに配置されました。

続けて、管理者用の設定を自分のユーザーから使えるようにします。

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

`admin.conf` はクラスタを管理できる鍵を含むので、公開しません。

### コントロールプレーンは「レストランの運営」

| 部品 | たとえ | 仕事 |
|---|---|---|
| kube-apiserver | 受付 | 注文も報告も、ここを通る |
| etcd | 注文台帳 | クラスタの状態を記録する |
| controller-manager | 店長 | 台帳の「あるべき状態」との差を埋める |
| scheduler | 案内係 | 新しいPodを置くノードを決める |
| kubelet | 各厨房の料理長 | 自分のノードの担当分を動かして報告する |

![コントロールプレーンの部品の図。kubectlの依頼をkube-apiserverが受け、etcdに記録し、controller-managerとschedulerとkubeletがapiserverを見て動く](/images/kubeadm-cluster-on-gce/control-plane-restaurant.png)
*コントロールプレーンの部品の関係。アイコンはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

```
「nginxを2個」
  → apiserver が etcd に記録
  → controller-manager が、足りないPodの記録を作る
  → scheduler が、置くノードを決める
  → そのノードの kubelet が気づいて、containerd に起動を頼む
```

部品同士が直接指示し合うのではなく、**apiserverの記録を見て、自分の仕事をします**。あるべき状態に近づけ続けるこの動きが reconcile です。

### この時点では NotReady

`init` の直後は、次の状態でした。

| 状態 | 理由 |
|---|---|
| ノードが `NotReady` | Podのネットワーク（CNI）がまだ無い |
| CoreDNS が `Pending` | 配置できるノードが無い |
| etcd や kube-apiserver は `Running` | ノードのネットワークを直接使うので、CNIが無くても動く |

「失敗した」のではなく、**次に足りないものが見えている状態**です。

---

## CalicoでPodのネットワークを作る

Kubernetesでは、Podがそれぞれ自分のIPアドレスを持ち、ノードをまたいで通信します。これを実現するのが **CNI** で、今回は Calico を使いました。

### なぜVXLANで包むのか

今回の構成では、Google CloudのVPCは、PodのIPアドレスの行き先を知りません。そこで、Pod同士の通信を、ノードのIPアドレス宛ての「封筒」に入れて運びます。この方式の1つが **VXLAN** です。

```
 [中身]  Pod A → Pod B
 [封筒]  ノード1 → ノード2     ← VPCはこの宛先だけを見て運ぶ
```

Calicoの設定には、サブネットをまたぐときだけ包む `VXLANCrossSubnet` もあります。今回のworker 2台は同じサブネットにあるため、常に包む `VXLAN` を選びました。

### 導入

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/v3_projectcalico_org.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/tigera-operator.yaml
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/custom-resources.yaml
```

取得した `custom-resources.yaml` は、`encapsulation` が `VXLANCrossSubnet` でした。`VXLAN` に書き換え、**結果を確認してから**適用します。`cidr` は、`kubeadm init` で指定した範囲と合わせます。

```bash
sed -i 's/encapsulation: VXLANCrossSubnet/encapsulation: VXLAN/' custom-resources.yaml
grep -n -E "cidr|encapsulation" custom-resources.yaml
kubectl create -f custom-resources.yaml
kubectl get tigerastatus
```

実は、私は書き換えを実行し忘れたまま適用し、あとから次のコマンドで直しました。上の「書き換えてから適用する」順番は、そのままの形では試していません。

```bash
kubectl patch installation default --type=json -p='[{"op":"replace","path":"/spec/calicoNetwork/ipPools/0/encapsulation","value":"VXLAN"}]'
kubectl get ippools.projectcalico.org -o yaml | grep -E "cidr|vxlanMode|ipipMode"
```

登録済みの設定を書き換えると、operatorが実際の状態まで合わせ、`vxlanMode` が `Always` になりました。これも reconcile の例です。

`tigerastatus` がすべて利用可能になると、ノードは `Ready` になり、CoreDNSも `Running` になりました。

---

## VMはいつNodeになるのか

workerの2台には準備のソフトを入れましたが、この時点で `kubectl get nodes` に表示されるのは、コントロールプレーンの1台だけでした。workerを仲間に加えるのが `kubeadm join` です。

**ソフトを入れただけでは、Nodeになりません。** Nodeは、APIサーバに登録された「このマシンはPodを動かせる」という記録です。

![joinの前後の図。joinの前はworkerにソフトが入っているだけでNodeの記録に無く、joinの後はkubeletが動いてNodeの記録に追加される](/images/kubeadm-cluster-on-gce/join-state.png)
*joinの前後。VMにソフトを入れただけでは、Nodeの記録に載りません。アイコンはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

コントロールプレーンで、参加用のコマンドを作ります。

```bash
sudo kubeadm token create --print-join-command
```

表示されたコマンドを、**workerで** `sudo` を付けて実行します。次は形を示すイメージで、`<...>` は実際の値に置き換わります。

```bash
sudo kubeadm join <APIサーバのアドレス>:6443 --token <トークン> \
  --discovery-token-ca-cert-hash sha256:<ハッシュ>
```

| 指定 | 役割 |
|---|---|
| `--token` | 参加の手続きに使う、期限のある合言葉 |
| `--discovery-token-ca-cert-hash` | 接続先のルートCAの公開鍵が、想定どおりかを確認する値 |

参加の流れでは、worker側で鍵のペアを作り、証明書の署名要求（CSR）を出します。たとえるなら、新しい社員が受付で身分を示し、社員証を発行してもらうイメージです。

![kubeadm joinの流れの図。workerが接続し、CAハッシュで接続先を確認し、鍵のペアを作って署名要求を出し、署名された証明書を受け取ってkubeletがNodeとして登録される](/images/kubeadm-cluster-on-gce/join-flow.png)
*joinの流れ（簡略図）。公式ドキュメントで確認できたのは、トークン、CAハッシュによるルートCAの確認、workerで作った鍵のペアのCSRの部分です。証明書の発行から後ろは、私の環境での観察と理解にもとづきます*

参加が終わると、kubeletがNodeを登録し、そのノードにも `calico-node` と `kube-proxy` のPodが配置されます。私の環境では、`calico-node` の初期化中は `NotReady` で、約2分以内に `Ready` になりました。

コントロールプレーンで確認します（`AGE` などは省略し、ノード名は短くしています）。

```
NAME           STATUS   ROLES           VERSION
k8s-cp-1       Ready    control-plane   v1.37.3
k8s-worker-1   Ready    <none>          v1.37.3
k8s-worker-2   Ready    <none>          v1.37.3
```

workerの `ROLES` の `<none>` は、役割を表すラベルが付いていないだけで、異常ではありません。

そのあと、nginxのPodを2つ作り、別々のノードに配置されたことと、ノードをまたぐ通信がHTTP 200になることを確認しました。

---

## つまずいた点

### pauseイメージの版が違っていた

`pause` は、Podの土台になる小さなコンテナです。kubeadmが想定する版を調べると `3.10.2`、containerdの既定の設定は `3.10.1` でした。

```bash
kubeadm config images list
sudo containerd config dump | grep -n "sandbox = "
```

今回は、containerd側をkubeadmに合わせました。

```bash
sudo sed -i "s#registry.k8s.io/pause:3.10.1#registry.k8s.io/pause:3.10.2#" /etc/containerd/config.toml
sudo systemctl restart containerd
```

版の値は環境によって変わるので、置き換える前に両方を確認してください。

### gcloudをVMの中で実行した

`gcloud compute ssh` は手元のPCで実行するコマンドです。VMの中で実行すると、アカウントが選ばれていないというエラーになりました。

案内に従ってVMの中で `gcloud auth login` をすると、自分の認証情報がVMに残ります。**ログインせずに、手元の端末に戻ります。**

| プロンプトの末尾（私の環境） | 場所 |
|---|---|
| `%` | 手元のPC |
| `$` | VMの中 |

### joinをコントロールプレーンで実行した

`kubeadm join` をコントロールプレーンで実行してしまい、`kubelet.conf` がすでにある、ポート10250が使用中、といった事前チェックのエラーで止まりました。

このときは、実行する場所が間違っていただけでした。エラーを無視するオプション（`--ignore-preflight-errors`）や `kubeadm reset` は使わず、workerで実行し直しました。

---

## まとめ

| 順 | 足りないもの | 埋めるもの |
|---|---|---|
| 1 | 動かす場所 | TerraformでVPCとVM |
| 2 | 通信を中継するOSの設定 | カーネルモジュール、sysctl |
| 3 | コンテナを動かす係 | containerd |
| 4 | 組み立てる道具と、ノードの係 | kubeadm、kubelet、kubectl |
| 5 | 司令塔 | `kubeadm init` |
| 6 | Podのネットワーク | Calico |
| 7 | アプリを動かす場所 | `kubeadm join` |

手順を「足りないものを埋める」流れで見ると、`NotReady` やエラーも、次に何が必要かを知る手がかりになりました。

次回は、このクラスタの上で **Service と Ingress の通信**を追います。

使わないVMは停止しておきましょう。停止中も、ディスクなどの料金はかかります。

## 参考

- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [kubeadm init](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/)
- [kubeadm join](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-join/)
- [Calico: System requirements](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements)
- [IAP: Using TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)
- [Cloud NAT overview](https://docs.cloud.google.com/nat/docs/overview)
- [Google Cloud: アイコン ライブラリ](https://cloud.google.com/icons)
- [Kubernetes Icons Set](https://github.com/kubernetes/community/tree/master/icons)（Apache-2.0 または CC-BY-4.0）