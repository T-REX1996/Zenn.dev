---
title: "Serviceの先で何が起きているのか。1つのリクエストがIngressを通ってPodに届くまで"
emoji: "🚪"
type: "tech"
topics: ["kubernetes", "service", "ingress", "contour", "googlecloud"]
published: true
---

## はじめに

前回の記事では、別のノードのPodに、通信がVXLANで包まれて届くことを確かめました。今回は、その上にあるServiceとIngressの通信を追います。

クラウドで構築したときに、AWSのALBやGoogle Cloudのロードバランサーに、どのように同期しているのかが理解できませんでした。
ServiceやIngressのどの設定が、どのように同期されるのかが分からなかったです。

そこで、まず自分で組んだクラスタで、`/b` へのリクエスト1つが、どこを通ってPodに届くのかをたどります。そのあとで、クラウドのロードバランサーに何が同期されるのかを整理します。

![/b へのリクエストの通り道の図。手元のPCからIAPのSSHトンネルでコントロールプレーンに届き、worker-1のNodePortとEnvoyを通って、worker-2のapp-bのPodに届く](/images/kubernetes-service-ingress/request-path.png)
*`/b` へのリクエストの通り道。Podのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

## 検証した構成

これまでの記事と同じ構成です。Kubernetes v1.37.3、Calico v3.33.1を使い、Google CloudのVM 3台（コントロールプレーン1台、worker 2台）で動かしました。

![Google Cloudの構成図。手元のPCからIAP経由でVPC内のVM 3台にSSHし、VMから外へはCloud NATを通る](/images/kubernetes-service-ingress/gcp-architecture.png)
*Google Cloudの構成。アイコンはGoogle Cloudの公式アイコン（IAPとCloud NATは分類アイコン）*

出力に含まれるIPアドレスやチェーン名は、例の表記に置き換えています。

## PodのIPは変わる

nginxのPodを2つ動かし、その前にServiceを作りました。

```bash
kubectl create deployment web --image=nginx --replicas=2
kubectl expose deployment web --port=80
kubectl get service web
kubectl get endpointslices -l kubernetes.io/service-name=web
```

Serviceには、クラスタの中だけで使える固定のIP（`CLUSTER-IP`）が付きます。EndpointSliceには、今の振り分け先のPodのIPが並びます。`kubectl describe service web` を見ると、`Selector: app=web` の条件に合うPodが、振り分け先になっていました。

次に、Podを1つ削除しました。Deploymentが2個を保つので、新しいPodが作られます。

![Podを削除する前と後の図。削除の前はEndpointSliceがIP1とIP2を持ち、Pod 2を削除すると、ReplicaSetが新しいPod 3を作り、EndpointSliceはIP1とIP3に更新される。ServiceのIPは変わらない](/images/kubernetes-service-ingress/pod-replace.png)
*Podを1つ削除したときの変化（IPは例の表記）。Podのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

裏では、次の順で進むと理解しています。どの係も、APIサーバの記録を見て、自分の仕事をします。

![Podを削除したあとの流れの図。APIサーバが削除の依頼を受け、ReplicaSetの係が新しいPodの記録を作り、schedulerとkubeletがPodを起動し、EndpointSliceの係が振り分け先を更新し、各ノードのkube-proxyが転送ルールを書き直す](/images/kubernetes-service-ingress/pod-replace-steps.png)
*削除してから、転送ルールが直るまで（仕組みの理解を図にした簡略図）。アイコンはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）。ReplicaSetとEndpointSliceの係は、controller-managerの中にあります*

確認したのは、削除の前と後の状態です。PodのIPは変わり、EndpointSliceは新しいPodのIPに更新され、ServiceのIPは変わりませんでした。呼ぶ側は、何も変えずに、同じServiceへの接続で `200` を受け取れました。

代わりのPodを作るのは、ReplicaSetで、Serviceではありません。Serviceは、変わらない入口の定義です。

## 名前で呼べるのはなぜか

nginxのPodの中から、名前を調べます。

```bash
kubectl exec deploy/web -- getent hosts web
kubectl exec deploy/web -- cat /etc/resolv.conf
```

返ってきたのは、PodのIPではなく、ServiceのIPでした。名前は `web.default.svc.cluster.local` です。

### CoreDNSがしていること

この名前に答えているのが、CoreDNSです。Kubernetesのクラスタ内のDNSサーバとして動くアドオンで、今回は `kube-system` に2個のPodがありました。

![CoreDNSの図。nginxのPodがkube-dnsのServiceに問い合わせ、CoreDNSのPodがServiceのIPを答える。CoreDNSはAPIサーバの記録を監視し、クラスタの外の名前は上流のDNSへ転送する](/images/kubernetes-service-ingress/coredns.png)
*名前を調べるときの流れ（簡略図）*

`resolv.conf` の `nameserver` は、`kube-dns` というServiceのIPと同じでした。CoreDNSなのに名前が `kube-dns` なのは、以前の `kube-dns` というServiceの名前に頼るアプリと、互換にするためだと説明されています。DNSも、ServiceとPodの組み合わせで動いています。

```bash
kubectl get service -n kube-system kube-dns
kubectl get endpointslices -n kube-system -l kubernetes.io/service-name=kube-dns
```

CoreDNSは、KubernetesのAPIサーバとつながり、記録を監視しています。`kubectl expose` をしただけで `web` という名前が引けたので、DNSへの登録作業はしていません。

`resolv.conf` は、kubeletがPodごとに設定します。`search` の行には、`default.svc.cluster.local` などが並んでいて、`web` のような短い名前は、後ろにこれを足して調べられます。最初の `default` は、問い合わせるPodのNamespaceです。別のNamespaceのServiceは、`web.default` のようにNamespaceを付けて指定します。この指定の仕方は、今回は試していません。

クラスタの中の名前ではない問い合わせは、CoreDNSの既定の設定では、上流のDNSへ転送されます。

名前解決の役割は、名前をServiceのIPに変えるところまでです（`ClusterIP` のServiceの場合）。どのPodに送るかは、次の仕組みが決めます。

## ServiceのIPを、PodのIPに書き換える

ServiceのIPは、どのマシンのネットワークカードにも付いていません。それでも届くのは、各ノードで、宛先がPodのIPに書き換えられるからです。

![ServiceのIP宛ての通信が、ノードのiptablesでKUBE-SERVICES、KUBE-SVC、KUBE-SEPの順に進み、宛先がPodのIPに書き換わる図。kube-proxyはルールを書くだけで、通信は通らない](/images/kubernetes-service-ingress/service-rewrite.png)
*宛先が書き換わるまで（簡略図。`KUBE-SEP` の中身は未確認）。アイコンはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

図の①から③の順に、実際のルールを見ていきます。今回のkube-proxyは `iptables` の方式でした。

```bash
kubectl get configmap -n kube-system kube-proxy -o yaml | grep 'mode:'
sudo iptables -t nat -S KUBE-SERVICES | grep default/web
```

出てきたルールは、「ServiceのIPの80番宛てなら、`web` 用のチェーンへ進む」というものでした。次に、そのチェーンの中を見ます。

```bash
sudo iptables -t nat -S <KUBE-SVCで始まるチェーン名>
```

振り分けの行を抜き出すと、次の形です（IPとチェーン名は置き換えています）。

```
-A KUBE-SVC-XXXX -m comment --comment "default/web -> <PodのIP1>:80" -m statistic --mode random --probability 0.50000000000 -j KUBE-SEP-AAAA
-A KUBE-SVC-XXXX -m comment --comment "default/web -> <PodのIP2>:80" -j KUBE-SEP-BBBB
```

1行目は、50%の確率で当たります。当たらなければ、2行目が必ず受けます。振り分け先が2つなので、半分ずつになります。順番に交互に選ぶわけでも、Podの混み具合を見るわけでもありません。

Podを削除して作り直すと、このルールの中のIPも、新しいPodのIPに書き換わりました。ルールを書き直すのは、各ノードのkube-proxyです。通信そのものは、kube-proxyのプログラムを通りません。

ルールの行き先の `KUBE-SEP-…` というチェーンが、宛先をPodのIPに書き換える段だと理解しています。このチェーンの中身は、今回は確認していません。

## Ingressで入口を1つにする

Serviceは、同じアプリのPodから1つを選びます。1つの入口で、パスによって別のアプリに振り分けるには、Ingressを使います。

Ingressは、「このパスは、このServiceへ」という案内表です。表を書くだけでは何も起きないので、表を読んで処理する部品（Ingressコントローラー）が要ります。

よく使われていた ingress-nginx は、2026年3月にリポジトリがアーカイブされました。Kubernetesのドキュメントは、IngressよりGateway APIを勧めています。今回は、仕組みを学ぶためにIngressを使い、コントローラーは Contour にしました。Contour 1.33.8の対応表には、Kubernetes 1.35から1.37が載っています。

```bash
curl -fsSL -o contour.yaml https://projectcontour.io/quickstart/contour.yaml
grep 'image:' contour.yaml
kubectl apply -f contour.yaml
```

このURLは版が固定されていないので、適用する前に、イメージの版を確認しました。

役割は、次のように分かれています。ContourがIngressなどの記録を読み、Envoyに設定を送ります。利用者の通信を受けるのは、Envoyです。

![設定の道と通信の道の図。ContourがIngressを読んでEnvoyに設定を送る。利用者の通信はEnvoyが受け、パスが/aならapp-aのPod、/bならapp-bのPodに送る](/images/kubernetes-service-ingress/ingress-overview.png)
*Ingress、Contour、Envoyの役割（簡略図）。アイコンはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）で、ContourとEnvoyはPodの絵で表しています*

振り分け先のアプリには、受け取ったリクエストと自分のホスト名を返す `traefik/whoami` を2つ使いました。

```bash
kubectl create deployment app-a --image=traefik/whoami:v1.12.0
kubectl create deployment app-b --image=traefik/whoami:v1.12.0
kubectl expose deployment app-a --port=80
kubectl expose deployment app-b --port=80
```

Ingressは次の内容です。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo
spec:
  rules:
    - http:
        paths:
          - path: /a
            pathType: Prefix
            backend:
              service:
                name: app-a
                port:
                  number: 80
          - path: /b
            pathType: Prefix
            backend:
              service:
                name: app-b
                port:
                  number: 80
```

`ingressClassName` は指定していません。Contourは、起動時にクラスを指定していない場合、指定のないIngressも処理します。

Envoyの前には、`envoy` という同じ名前のServiceがあります。種類は `LoadBalancer` で、外部のロードバランサーを用意していないので、`EXTERNAL-IP` は `<pending>` のままでした。それでも、ノードで受け付けるポート（NodePort）は割り当てられます。

コントロールプレーンのVMから、workerのNodePortに接続しました。

```bash
kubectl get service -n projectcontour
curl -s http://<workerのIP>:<NodePort>/a
curl -s http://<workerのIP>:<NodePort>/b
curl -s -o /dev/null -w '%{http_code}\n' http://<workerのIP>:<NodePort>/c
```

`/a` には `app-a` が、`/b` には `app-b` が応答し、どのルールにも合わない `/c` は `404` でした。

アプリが受け取ったリクエストには、`X-Forwarded-For` などの行が足されていました。アプリから見た接続元は、EnvoyのPodです。Envoyがいったん接続を受けて、別の接続でアプリに送るためです。

この `envoy` のServiceは、`externalTrafficPolicy: Local` でした。ノードに届いた通信は、そのノードにあるEnvoyに送られます。

## 手元のPCから確かめる

VMには外部IPを付けていません。そこで、IAPを通したSSHの接続の中に、ポート転送を作りました。

```bash
gcloud compute ssh <コントロールプレーンのVM名> --zone=asia-northeast1-a --tunnel-through-iap -- -N -L 8080:<workerのIP>:<NodePort>
```

別の端末で接続します。

```bash
curl -s http://localhost:8080/a
curl -s http://localhost:8080/b
```

手元のPCからも、パスで振り分けられました。

`/b` を確認したとき、受け取ったEnvoyはworker-1にあり、`app-b` のPodはworker-2にありました。アプリから見た接続元のIPが、worker-1のEnvoyのPodだったことから分かります。2つの間は別のノードなので、今回の設定では、前回の記事で見たVXLANで運ばれます。包まれたパケットそのものは見ていません。

アプリの `X-Forwarded-For` に出たのは、手元のPCではなく、コントロールプレーンのIPでした。SSHのトンネルの出口で、接続し直されるためと考えています。

ファイアウォールに、NodePortや8080番をインターネットへ開ける設定は足していません。

## IAPの補足

IAP（Identity-Aware Proxy）のTCP転送は、外部IPのないVMに、暗号化したHTTPSの通り道で接続する仕組みです。`gcloud compute ssh --tunnel-through-iap` は、SSHの接続をHTTPSで包んでVMに届けます。

今回の接続は、3つが重なっていました。

![3つの重なりの図。外側がIAPの通り道、その中がSSHの接続、一番内側がポート転送で運ぶWebの通信](/images/kubernetes-service-ingress/iap-layers.png)
*IAP、SSH、ポート転送の重なり（簡略図）*

IAPを通れるのは、IAMで権限を持つ利用者だけです。トンネルを使うためのロールは「IAP-secured Tunnel User」（`roles/iap.tunnelResourceAccessor`）で、プロジェクトのオーナーは権限を持つと書かれています。`gcloud` でSSHするには、ほかの権限も要ります。VMへのログインには、別にOS LoginやSSHの鍵が使われます。

VM側には、IAPが使う送信元の範囲 `35.235.240.0/20` からの通信を許可するファイアウォールのルールが要ります。今回は、SSHの22番だけを許可しました。VMにログインしたときに表示される前回の接続元も、この範囲の中でした。

ルールを足しただけで、ほかの入口が閉じるわけではありません。ドキュメントでは、IAPからだけ接続させたい場合は、SSHを全世界に許可している既定のルールを無効にすることを勧めています。

制限もあります。大量のデータ転送には向いていません。また、1時間操作がないと、接続は切れます。

Webアプリの手前でログインを求める使い方も、IAPと呼ばれます。こちらはロードバランサーの後ろのアプリを守る機能で、必要なロールも違います。今回使ったのは、TCP転送のほうです。

## クラウドのロードバランサーには、何が同期されるのか

:::message
この章は、公式ドキュメントを整理したものです。今回のクラスタではクラウドのロードバランサーを作っていないので、試していません。
:::

Ingressは通信の通り道ではなく、記録です。その記録を読んで、実際にパスで振り分けるのがだれかで、経路が2つに分かれます。

![2つの方式の通信経路の図。方式Aは、準備でコントローラーがIngressを読んでクラウドのロードバランサーを作り、通信は1番で利用者からロードバランサー、2番でPodへ届く。方式Bは、通信が1番でクラウドのロードバランサー、2番でノードのNodePort、3番でEnvoy、4番でappのPodへ進む。準備として、Serviceからロードバランサーが作られ、ContourがIngressを読んでEnvoyに設定を送る](/images/kubernetes-service-ingress/lb-paths.png)
*橙の線と①からの番号が利用者の通信の順、灰色の線と「準備」が通信の前に済ませる設定の流れ（簡略図）。方式Aは、Podへ直接送る構成の場合です。Ingress、Service、Pod、ノードはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）。ロードバランサーはGoogle Cloudの公式アイコン（分類「ネットワーク」）で、ALBの場合も同じ絵で表しています。ContourとEnvoyはPodの絵にしています*

**方式A**では、コントローラーがIngressを読み、クラウドのAPIを呼んでロードバランサーを作ったり直したりします。「同期」とはこのことだと、整理しました。Podへ直接送るのは、GKEのNEGや、ALBの `ip` の方式の場合です。ALBの既定の `instance` の方式は、NodePortを経由します。

**方式B**では、`type: LoadBalancer` のServiceをきっかけにロードバランサーが作られ、パスはEnvoyが読みます。今回確かめたのは、③と④にあたる部分です。EnvoyがappのServiceのIPを経由しないことは、私の理解で、実機では確認していません。

### 何が対応するのか

方式Aの主な対応は、次のとおりです。

| Ingressの設定など | AWS（ALB） | Google Cloud（GKE Ingress） |
|---|---|---|
| `path` | ALBのルール | URLマップのパスのルール |
| `backend` のService | ターゲットグループ | バックエンドサービス |
| ポートやTLS | リスナー | ターゲットプロキシなど |
| 振り分け先 | NodePort（`instance`）かPod（`ip`） | NEG（PodのIPの一覧） |

クラウドのコンソールで直接直しても、コントローラーに上書きされることがあります。直すのは、Kubernetesの側の記録です。

### GKE IngressとGKE Gateway API

GKEのドキュメントは、GKE Ingressはメンテナンスモードだとして、GKE Gateway APIを勧めています。

![GKE IngressとGKE Gateway APIの違いの図。Ingressは入口の設定、パス、行き先を1つの記録に書く。Gateway APIはGatewayClass、Gateway、HTTPRouteに分けて書く。どちらもGoogleが運用するコントローラーが読んでロードバランサーを作り、通信は設定の記録を通らない](/images/kubernetes-service-ingress/gke-gateway.png)
*記録の分け方の違い（簡略図）。通信は、Podへ直接送る構成の場合です。Ingress、PodはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）、ロードバランサーはGoogle Cloudの公式アイコン（分類「ネットワーク」）です*

大きな違いは、基盤の担当が入口（Gateway）を、アプリの担当がルール（HTTPRoute）を、分けて書けることです。ヘッダーによる振り分けや重み付けも、Ingressでは独自のアノテーションが必要ですが、Gateway APIには標準で用意されています。

## つまずいた点

ポート転送のコマンドを、VMの中で実行してしまいました。`gcloud` が「アカウントが選ばれていない」というエラーになり、VMの中の `curl` は何も表示しませんでした。`gcloud` は手元のPCで実行します。

画面の出力を、そのままターミナルに貼り付けて、`command not found` になったこともあります。貼るのは、コマンドの行だけにします。

## おわりに

最初は、クラウドのALBやロードバランサーに、ServiceやIngressの何がどう同期されるのかが分かりませんでした。

自分で組んだクラスタで順にたどり、設定の流れと通信の流れを分けて図にすると、整理できました。Ingressは記録で、通信がその中を通るわけではありません。それを読むコントローラーがいて、パスを見て振り分ける役が別にいます。

クラウドのロードバランサーは、まだ自分で作って確かめていません。仕事で使うマネージドの構成も、「これは記録なのか、通信が通る場所なのか」を分けて見ていこうと思います。

次は、workerを1台止めたときに、Podがどう回復するかを書きます。

## 参考

- [Kubernetes: Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes: DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes: Customizing DNS Service](https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/)
- [CoreDNS: kubernetes plugin](https://coredns.io/plugins/kubernetes/)
- [Kubernetes: Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes: Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [kubernetes/ingress-nginx](https://github.com/kubernetes/ingress-nginx)
- [Contour: Compatibility Matrix](https://projectcontour.io/resources/compatibility-matrix/)
- [Contour: Ingress](https://projectcontour.io/docs/1.33/config/ingress/)
- [Contour: Architecture](https://projectcontour.io/docs/main/architecture/)
- [traefik/whoami](https://github.com/traefik/whoami)
- [Kubernetes Icons Set](https://github.com/kubernetes/community/tree/master/icons)（Apache-2.0 または CC-BY-4.0）
- [IAP: Using TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)
- [IAP: TCP forwarding overview](https://docs.cloud.google.com/iap/docs/tcp-forwarding-overview)
- [IAP: Overview](https://docs.cloud.google.com/iap/docs/concepts-overview)
- [AWS Load Balancer Controller: How it works](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/how-it-works/)
- [Amazon EKS: AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)
- [GKE: Ingress](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/ingress)
- [GKE: Gateway API](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/gateway-api)
- [GKE: LoadBalancer Service](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service-load-balancer)
- [Google Cloud: アイコン ライブラリ](https://cloud.google.com/icons)
