---
title: "IngressをIstioに置き換えると何が変わるのか。自分で組んだクラスタで確かめた"
emoji: "🛂"
type: "tech"
topics: ["kubernetes", "istio", "envoy", "ingress", "googlecloud"]
published: true
---

## はじめに

[前に書いた記事](https://zenn.dev/ukrocksre/articles/kubernetes-service-ingress)では、1つのリクエストがIngressを通ってPodに届くまでを追いました。

次はIstioです。ただ、名前はよく聞くものの、「Ingressで振り分けられているのに、何がうれしいのか」が自分の中ではっきりしていませんでした。そこで、同じクラスタにIstioを入れて、入口を置き換えながら確かめることにしました。

先に、今の自分の言葉でまとめると、こうなります。

> Ingressは入口の振り分けが中心。Istioは、各Podの横のEnvoyで、Pod同士の通信も制御できる。

この一文に納得するまでにやったことを、順に書きます。

## 違いは「中継役がどこにいるか」

ここでいう中継役は、通信をいったん受け取って、行き先や扱いを決めるプログラムです。

![3段の比較図。KubernetesのServiceだけの場合は、行き先のIPを書き換えるだけで中継役のプログラムはいない。Ingressの場合は入口に中継役がいる。Istioの場合は入口に加えて、各Podの横にも中継役がいる](/images/kubernetes-ingress-to-istio/where.png)
*中継役のいる場所（簡略図）。アイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

Istio（サイドカー方式）で、入口やPodの横に置く中継役がEnvoyです。kube-proxyは行き先のIPを書き換える転送ルールを作るだけで、通信を受け取る中継役ではありません。

## 検証した構成

- Kubernetes v1.37.3（kubeadm）、Calico
- Google CloudのVM 3台（コントロールプレーン1台、worker 2台）
- Istio 1.32.1（`default`プロファイル、サイドカー方式）
- アプリは、リクエストの内容を返す[traefik/whoami](https://github.com/traefik/whoami)を`app-a`、`app-b`として2つ
- もともとの入口は、Contourが受けるIngress

Istio 1.32は、Kubernetes 1.33から1.37に対応しています。出力のIPアドレスは、例の表記に置き換えています。

## 入れる前に、空きを数えた

正直なところ、最初は「なぜ入れる前にCPUとメモリを計算するのか」がピンと来ていませんでした。

Kubernetesは、Podを置くときに、予約（requests）が入るノードを探します。実際の使用量ではありません。レストランで、客がまだ食べていなくても、予約席には他の人を座らせないのと同じです。

インストールされる内容は、適用せずに表示できます。

```bash
istio-1.32.1/bin/istioctl manifest generate | grep -A2 'requests:'
```

| 部品 | CPU | メモリ |
| --- | --- | --- |
| istiod（指示を出す側） | 500m | 2048Mi |
| 入口のEnvoy | 100m | 128Mi |

istiodの2Giは、小さなVMには大きい値です。`kubectl describe nodes`で予約の残りを確かめてから、入れました。

```bash
istio-1.32.1/bin/istioctl x precheck
istio-1.32.1/bin/istioctl install
kubectl label namespace default istio-injection=enabled
kubectl rollout restart deployment app-a app-b web -n default
```

`install`の前に、Calicoの`bpfConnectTimeLoadBalancing`についての警告が出ました。これはeBPFを使う場合に影響する設定です。確認すると`bpfEnabled: false`だったので、変更していません。

作り直したPodは、`READY`が`1/1`から`2/2`になりました。アプリのコードもイメージも直していないのに、隣にEnvoyが増えています。ここは、実際に見ると少し不思議な感じがしました。

## istiodは地図を配り、Envoyが運ぶ

![2つの枠に分けた図。上の枠は事前の準備で、運用者がkubectlで設定を入れ、istiodがAPIサーバーから読んで、入口のEnvoyとapp-aのPodのEnvoyに配る。下の枠は通信で、クライアントのリクエストが入口のEnvoy、app-aのEnvoy、app-aの順に届き、istiodは通らない](/images/kubernetes-ingress-to-istio/flow.png)
*事前の準備と通信の流れ（簡略図）。人の絵は[Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）、PodはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

上の枠は通信が来る前の準備、下の枠はリクエストのたびに起きることです。

私がつまずいたのは、「istiodは通信のどこにいるのか」でした。答えは、どこにもいない、です。下の枠の通り道に、istiodは出てきません。

## Ingressを、GatewayとVirtualServiceに分ける

元のIngressは、`/a`を`app-a`へ、`/b`を`app-b`へ送るだけのものでした。Istioでは、これを「どこで受けるか」と「どこへ送るか」の2つに分けて書きます。

![Ingressの役割を2つに分ける図。Ingressは受けるホスト名とパスの振り分けをまとめて書くが、Istioでは、どこで受けるかをGatewayに、どこへ送るかをVirtualServiceに書く。お客さんは、玄関を開ける係のGatewayを通り、案内する係のVirtualServiceに行き先を教わる](/images/kubernetes-ingress-to-istio/roles.png)
*IngressとGateway、VirtualServiceの役割。IngressはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）、人、玄関、標識の絵は[Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）*

ホテルにたとえると、Gatewayは正面玄関を開ける係、VirtualServiceは「お部屋はあちらです」と案内する係です。玄関を開けただけでは、お客さんは行き先が分かりません。両方そろって、通信が届きます。

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: demo-gateway
  namespace: default
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "*"
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: demo
  namespace: default
spec:
  hosts:
  - "*"
  gateways:
  - demo-gateway
  http:
  - match:
    - uri:
        prefix: /a
    route:
    - destination:
        host: app-a
        port:
          number: 80
  - match:
    - uri:
        prefix: /b
    route:
    - destination:
        host: app-b
        port:
          number: 80
```

`prefix: /a`は`/abc`にも当てはまります。Ingressの`pathType: Prefix`とは区切り方が違うので、置き換えるときは注意が必要です。

このクラスタには外部のロードバランサーがないので、入口のServiceのClusterIPを、VMの中から呼びました。

```bash
curl -i http://<入口のClusterIP>/a
```

```
HTTP/1.1 200 OK
server: istio-envoy
...
Hostname: app-a-xxxxxxxxxx-xxxxx
X-Forwarded-Client-Cert: By=spiffe://cluster.local/ns/default/sa/default;...;URI=spiffe://cluster.local/ns/istio-system/sa/istio-ingressgateway-service-account
```

面白かったのは最後の行です。mTLSの設定はまだ何も書いていないのに、入口のEnvoyが身分を示して、暗号化した通信をしていました。これがmTLSです（後の「TLSとmTLSの違い」で説明します）。

### 分けると、何がうれしいのか

Ingressは1つにまとまっていて、小さな構成ならその方が楽です。分ける利点は、**変える理由が違うものを、別々に変えられる**ことです。

| 利点 | 具体例 | ホテルでいうと |
| --- | --- | --- |
| 担当を分けられる | 基盤の担当がポートや証明書を持つGatewayを、アプリの担当が行き先を書くVirtualServiceを管理する | 玄関の鍵は警備、案内板はフロント |
| 行き先を変えても、入口に触れない | `/a`の重みを変えるときは、VirtualServiceだけを直す | 部屋が変わっても、玄関は工事しない |
| 1つの入口を、複数で使える | アプリごとのVirtualServiceを、同じGatewayに結びつける | 玄関は1つで、宴会場と客室がそれぞれ案内を出す |
| 同じ書き方を、Pod同士にも使える | VirtualServiceの`gateways`に`mesh`を指定すると、クラスタ内の通信にも効く | 館内の移動にも、同じ案内のルールを使う |

今回は1人で小さな構成を動かしたので、担当分けの利点は実感していません。実感できたのは、次の節で重みやタイムアウトを変えたときに、Gatewayを一度も直さずに済んだことです。複数のVirtualServiceや`mesh`の指定は、試していません。

## ルールだけで、通信の行き方を変える

### 9対1に分ける

`/a`の送り先を2つにして、重みを付けます。

```yaml
    route:
    - destination:
        host: app-a
        port:
          number: 80
      weight: 90
    - destination:
        host: app-b
        port:
          number: 80
      weight: 10
```

100回呼んで、答えたアプリを数えました。

```
     93 Hostname: app-a
      7 Hostname: app-b
```

ぴったり90と10にはなりません。それでも、Podには一切触れずに割合が変わりました。新しい版を少しだけ試すときに、こう使うのだと実感できました。

### 1秒で打ち切る

whoamiは、`?wait=3s`を付けると3秒待ってから返します。`/a`のルールに`timeout: 1s`を足して、比べました。

| 設定 | ステータス | かかった時間 |
| --- | --- | --- |
| なし | 200 | 約3.0秒 |
| `timeout: 1s` | 504 | 約1.0秒 |

ただし、打ち切っても、アプリ側の処理が取り消されるとは限りません。登録のような処理でそのまま再試行すると、二重になる可能性があります。

## TLSとmTLSの違い

![TLSとmTLSの比較図。TLSでは、お店にあたるWebサーバーだけが身分証を見せ、お客さんのブラウザは見せない。mTLSでは、受ける側のapp-aのEnvoyに加えて、呼ぶ側の入口のEnvoyも身分証を見せる](/images/kubernetes-ingress-to-istio/tls.png)
*TLSとmTLSの違い（概念図。どちらも、確かめた後の通信は暗号化されます）。人の絵は[Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）*

身分証にあたるのが**証明書**です。どちらも通信を暗号化しますが、mTLS（相互TLS）は、呼ぶ側の身元も確かめます。

### 見せると、何ができるようになるのか

身分証は、見せること自体が目的ではありません。見た側が、**相手を確かめたうえで次の行動を決められる**ようになります。

| 見せる側 | 確かめる側 | できるようになること |
| --- | --- | --- |
| お店（受ける側） | お客さん（呼ぶ側） | 偽物のお店ではないと確かめてから、大事な情報を送れる |
| お客さん（呼ぶ側） | お店（受ける側） | 誰が来たかが分かり、身分証のない相手を断れる。記録も残せる |

ふだんのhttpsでは、お店はお客さんが誰かを身分証では確かめません。そのため、多くのWebサイトは、別にIDとパスワードでログインさせます。

mTLSでは、接続する時点で呼ぶ側が分かります。今回の確認では、次の2つがその結果です。

- `app-a`に届いたリクエストの`X-Forwarded-Client-Cert`に、呼んだのが入口のEnvoyであること（`.../sa/istio-ingressgateway-service-account`）が書かれていた
- 身分証を持たない`tmp`からの接続は、`STRICT`にすると切られた（`000`）

補足を3つ挙げます。

- Istioでは、証明書はistiodが発行し、更新も自動です。アプリは、普通のHTTPを話すだけです
- mTLSで分かるのは「相手が誰か」までです。「誰に呼ばせるか」を絞るには、AuthorizationPolicyという別の設定を使います（今回は試していません）
- 暗号化されるのはEnvoy同士の区間です。今回の`curl`から入口までは、普通のHTTPです

### 受け付ける通信を、mTLSだけにする

最初の状態では、Envoyのない相手からの暗号化していない通信も受け付けます。Envoyを入れていないnamespaceから呼ぶと、`200`が返りました。

```bash
kubectl run tmp -n app --rm -i --restart=Never --image=curlimages/curl -- curl -s -o /dev/null -w '%{http_code}\n' http://app-a.default/a
```

次に、`default` namespaceをmTLS必須にします。

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default
spec:
  mtls:
    mode: STRICT
```

同じコマンドは、`000`になりました。HTTPの応答が返る前に、接続が切られています。入口のEnvoy経由では、引き続き`200`です。

![STRICTにした後の図。証明書を持つ入口のEnvoyからapp-aのPodへは200で通り、Envoyのないtmpのpodからは接続できず000になる](/images/kubernetes-ingress-to-istio/strict.png)
*`STRICT`にした後の確認結果。Podのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

`tmp`は入口を通らず、`app-a`を直接呼んでいます。入口のIngressだけでは、この通信は止められません（Kubernetesの標準では、NetworkPolicyで制限します）。「Pod同士の通信も制御できる」の意味が、ここで腑に落ちました。

## どこまで届いたかは、ログで追える

`Telemetry`でアクセスログを有効にすると、Envoyが1件ずつ記録します。

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  accessLogging:
  - providers:
    - name: envoy
```

入口のEnvoyの1行から、返したコード（`200`）、かかった時間、選んだ送り先（`outbound|80||app-a.default.svc.cluster.local`）、実際に送ったPodのIPが分かりました。

## 良いことばかりではない

- サイドカー方式では、Podの数だけEnvoyが増えます。標準では1つにつきCPU 100m、メモリ128Miを予約します
- 通信の間に中継役が増えるので、失敗したときに調べる場所も増えます
- パスで振り分けるだけなら、Ingressで足ります

Podごとに入れないambient方式もありますが、今回は試していません。

## まとめ

| | Ingress | Istio（今回の構成） |
| --- | --- | --- |
| 制御する場所 | 主に入口 | 入口と、Pod同士の通信 |
| 書くもの | Ingress | Gateway、VirtualServiceなど |
| 今回確かめたこと | パスでの振り分け | 加えて、重み、タイムアウト、mTLS |
| 増えるもの | 入口のController | istiodと、PodごとのEnvoy |

YAMLを書くこと自体は、AIに手伝ってもらえる時代だと思います。それでも、「この指定はどのEnvoyに配られて、通信のどこで効くのか」が分かっていないと、動かないときに手が止まります。今回の確認は、その地図を作る作業でした。

次は、これらのYAMLをGitで管理して、Argo CDで反映するところを試します。

## 参考

- [Istio: Supported Releases](https://istio.io/latest/docs/releases/supported-releases/)
- [Istio: Traffic Management](https://istio.io/latest/docs/concepts/traffic-management/)
- [Istio: Security](https://istio.io/latest/docs/concepts/security/)
- [Istio: Architecture](https://istio.io/latest/docs/ops/deployment/architecture/)
- [Istio: Platform Prerequisites](https://istio.io/latest/docs/ambient/install/platform-prerequisites/)
- [Kubernetes: Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes: Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [traefik/whoami](https://github.com/traefik/whoami)
- [Kubernetes Icons Set](https://github.com/kubernetes/community/tree/master/icons)（Apache-2.0 または CC-BY-4.0）
