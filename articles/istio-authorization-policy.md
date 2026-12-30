---
title: "AuthorizationPolicyで、Podへの通信を「誰が・何を」で絞る。mTLSの000とは断り方が違った"
emoji: "🚧"
type: "tech"
topics: ["kubernetes", "istio", "envoy", "security", "googlecloud"]
published: false
---

## はじめに

[前の記事](https://zenn.dev/ukrocksre/articles/kubernetes-ingress-to-istio)では、IstioのmTLSを`STRICT`にして、Envoyのない相手からの通信を断りました。ただ、そこで分かるのは「相手が誰か」までです。身分証を持っている相手なら、何でもできてしまいます。

そこで今回は、AuthorizationPolicyを試しました。「誰が」「何を」してよいかを決める設定です。同じクラスタで試して、分かったことを書きます。

先に、結果をまとめます。

- ポリシーが1つもなければ、全員が通れる
- 許可のポリシーを1つ作ると、**載っていない相手は全員断られる**
- 身分証のない相手は`000`（mTLS）、身分証はあるのに許可がない相手は`403`（AuthorizationPolicy）と、断られ方が違う

## AuthorizationPolicyとは

Istioで、**Podへの通信を、誰が・何をしてよいかで許可したり断ったりする**設定です。建物でいうと、部屋ごとの入室許可リストです。社員証（mTLSの身分証）があっても、その部屋の許可リストに載っていなければ入れません。

![AuthorizationPolicy1つ分の中身を示した図。selectorでどのPodに効かせるかを選び、fromで誰が、toで何をを決める。両方に当てはまった通信に、actionの指定を適用する](/images/istio-authorization-policy/anatomy.png)
*ポリシー1つ分の中身（概念図）。絵は[Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）、PodはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

| 項目 | 決めること | 今回使ったもの |
| --- | --- | --- |
| `selector` | どのPodに効かせるか（ラベルで選ぶ） | `app: app-a` |
| `from`（`source`） | 誰が呼ぶか。証明書の名前（`principals`）、namespace、IPアドレスなどで指定する | `principals` |
| `to`（`operation`） | 何をするか。HTTPメソッド、パス、ポートなどで指定する | `methods`、`paths` |
| `action` | 当てはまったときの扱い。`ALLOW`（許可）、`DENY`（拒否）、`CUSTOM`（外部の判定）、`AUDIT`（ログだけ） | `ALLOW` |

判定するのは、対象のPodの横にいるEnvoyです。公式の説明では、各Envoyが認可の判定を行うエンジンを持っています。そのため、アプリのコードは変えずに、通信を絞れます。

`selector`を省くと、同じnamespaceのすべてのPodに効きます。今回は、`app-a`だけを狙うために指定しています。

## 検証した構成

前の記事と同じクラスタです。

- Kubernetes v1.37.3（kubeadm）、Calico、Google CloudのVM 3台
- Istio 1.32.1（サイドカー方式）。`default` namespaceは、サイドカーを自動で付けて、mTLSを`STRICT`にしてある
- アプリは、リクエストの内容を返す[traefik/whoami](https://github.com/traefik/whoami)を`app-a`、`app-b`として2つ
- 入口は、IstioのGatewayとVirtualService。`/a`は`app-a`、`/b`は`app-b`へ送る

このクラスタには外部のロードバランサーがないので、入口のServiceのClusterIPを、VMの中から`curl`で呼びました。

![検証した構成の図。VMの中からcurlで、istio-system namespaceの入口のEnvoyを呼ぶ。入口のEnvoyは、default namespaceのapp-aのPodとapp-bのPodへ送る。app-aにはAuthorizationPolicyが付き、app-bには付かない。istiodは、設定と証明書を配る](/images/istio-authorization-policy/setup.png)
*検証した構成（概念図）。VMはGoogle Cloudの[公式アイコン](https://cloud.google.com/icons)（Compute Engine）、PodはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

検証は、**Google Cloud（Compute Engine）のVM上に、kubeadmで作ったクラスタ**で行いました。GKEなどのマネージドサービスではありません。`curl`を打ったVMも、クラスタを構成するVMの1台です。

## 関門は2つある

mTLSとAuthorizationPolicyは、順番に通る2つの関門です。

![3つの呼び出し方を比べた図。Envoyのないpodからは、身分証の確認で000になる。Envoyのある別のpodからは、身分証は通るが許可リストに載っていないので403になる。入口のEnvoyからは、両方を通ってapp-aに届き200になる](/images/istio-authorization-policy/gates.png)
*2つの関門と、断られ方（概念図）。人の絵は[Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）、PodはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

| 関門 | 見ているもの | 断られたときの結果 |
| --- | --- | --- |
| mTLS（`STRICT`） | 証明書（身分証）を持っているか | 接続ごと切られる。HTTPの応答が返らず、`curl`は`000` |
| AuthorizationPolicy | 身分証の持ち主に、許可があるか | HTTPの応答が返る。`403`と`RBAC: access denied` |

身分証を確認するのが先で、そのあとに許可を確認します。

## ポリシーがなければ、全員が通れる

まず、今の状態を確認します。

```bash
kubectl get authorizationpolicy -A
```

```
No resources found
```

入口経由で`app-a`を呼ぶと、当然通ります。

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://<入口のClusterIP>/a
```

```
200
```

## 許可のポリシーを作ると、全員断られる

次のポリシーを入れます。部屋でいうと、`app-a`の入口に「許可リスト」の紙を貼って、**名前を1人も書かない**ようなものです。

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-nothing-app-a
  namespace: default
spec:
  selector:
    matchLabels:
      app: app-a
```

短いので、2つに分けて読みます。

**① 紙を貼る部屋を、ラベルで選ぶ**

`selector`の`app: app-a`は、「`app=app-a`というラベルが付いたPodに貼る」という意味です。ラベルは、Podに付けてある名札のようなものです。`app-b`には`app=app-b`の名札が付いているので、この紙は貼られません。

**② 紙には、名前が1人も書いていない**

`rules`がなく、`action`も省いています。`action`を省くと`ALLOW`（許可リスト）になります。許可リストなのに、載っている人がいないので、誰も入れません。

![ラベルとポリシーの関係を示す図。入口のEnvoyから、app=app-aのラベルが付いたPodに通信すると、中身が空の許可リストに当てはまらず403で断られる。app=app-bのラベルが付いたPodには許可リストがないので、200で通る](/images/istio-authorization-policy/selector.png)
*ラベルで選ばれたPodにだけ、許可リストが効く（概念図）。PodはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）、標識の絵は[Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）*

結果は、図のとおりです。

| 呼び先 | ラベル | 許可リスト | 結果 |
| --- | --- | --- | --- |
| `app-a`（`/a`） | `app=app-a` | ある（中身は空） | `403`。入口のEnvoyは身分証を持っているのに断られる |
| `app-b`（`/b`） | `app=app-b` | なし | `200`のまま |

ここで分かるのは、次の2つです。

- **どのPodを守るか**は、ラベルで決まる
- **誰を通すか**は、許可リストの中身で決まる。空なら、誰も通らない

## 入口のEnvoyだけを許可する

許可のポリシーを、もう1つ足します。相手は、証明書に書かれた名前（`principals`）で指定します。前の記事で`X-Forwarded-Client-Cert`に見えた、入口のEnvoyの名前です。

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-ingress-to-app-a
  namespace: default
spec:
  selector:
    matchLabels:
      app: app-a
  action: ALLOW
  rules:
  - from:
    - source:
        principals:
        - cluster.local/ns/istio-system/sa/istio-ingressgateway-service-account
```

適用した直後の`curl`は、まだ`403`でした。10秒待ってから3回呼ぶと、`200`でした。設定がEnvoyに届くまで、数秒かかります。

空のポリシーは、消していません。ALLOWのポリシーが複数あるときは、**どれか1つに当てはまれば通る**からです。

![app-aに付いた2つのALLOWポリシーの図。条件のないポリシーは何にも当てはまらない。入口のEnvoyかつGETかつ/aのポリシーは、3つとも満たすと当てはまる。どれか1つに当てはまれば通して200、どれにも当てはまらなければ断って403](/images/istio-authorization-policy/allow.png)
*複数のALLOWポリシーの判定（概念図）。絵は[Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）*

公式の説明では、判定の順番は次のとおりです。

1. 当てはまる`CUSTOM`のポリシーが、拒否と判断したら断る
2. 当てはまる`DENY`のポリシーがあれば断る
3. その対象に`ALLOW`のポリシーが1つもなければ通す
4. 当てはまる`ALLOW`のポリシーがあれば通す
5. それ以外は断る

今回は`ALLOW`だけを使いました。「ALLOWを作ったとたんに、載っていない相手が断られる」のは、3と5の組み合わせです。

## 身分証があっても、載っていなければ断られる

許可リストに載せたのは、入口のEnvoyだけです。では、**身分証を持っているのに、載っていない相手**はどうなるでしょうか。

![app-aの許可リストを示す図。身分証を持つ入口のEnvoyは、許可リストに載っているので通り、200になる。身分証を持つ別のPodは、許可リストに載っていないので、403で断られる](/images/istio-authorization-policy/notlisted.png)
*身分証があっても、リストに載っていなければ断られる（概念図）。PodはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

| 呼ぶ側 | 身分証（名前） | 許可リスト | 結果 |
| --- | --- | --- | --- |
| 入口のEnvoy | あり（`istio-system`の`istio-ingressgateway-service-account`） | 載っている | `200` |
| 別のPod（`default`） | あり（`default`の`default`） | 載っていない | `403` |

身分証は、**「誰か」を証明するだけ**です。通してよいかどうかは、許可リストと見比べて、別に決まります。

実際に、入口を通らず、サイドカー付きの別のPodから`app-a`を直接呼びました。

```bash
kubectl run tmp -n default --rm -i --restart=Never --image=curlimages/curl -- curl -s -o /dev/null -w '%{http_code}\n' http://app-a/a
```

結果は`403`でした。前の記事で、サイドカーのない`tmp`から呼んだときは`000`でした。同じ「断る」でも、止めた仕組みが違います。

## メソッドとパスでも絞る

許可の条件に、`to`で「何をしてよいか」を足します。

```yaml
  rules:
  - from:
    - source:
        principals:
        - cluster.local/ns/istio-system/sa/istio-ingressgateway-service-account
    to:
    - operation:
        methods: ["GET"]
        paths: ["/a"]
```

`from`と`to`が同じ項目の中にあるので、**両方を満たしたときだけ**当てはまります。公式の説明では、1つのルールは、送り元のどれか1つ、操作のどれか1つ、条件のすべてに当てはまったときに、一致とされます。

3通りの呼び方を、各10回ずつ試しました。

| 呼び方 | 結果 | 理由 |
| --- | --- | --- |
| `GET /a` | `200` ×10 | 3つとも満たす |
| `POST /a` | `403` ×10 | メソッドが違う |
| `GET /a/x` | `403` ×10 | パスが`/a`と完全には一致しない |

## つまずいたこと：結果が揺れた

最初にこの3通りを試したとき、`GET /a/x`は`403`のはずなのに、`200`が返りました。もう一度試すと`403`でした。

原因は、VirtualServiceに残っていた、前の記事の実験の設定でした。`/a`の10%を`app-b`へ送る重みが、残っていたのです。

```yaml
    route:
    - destination:
        host: app-a
      weight: 90
    - destination:
        host: app-b
      weight: 10
```

`app-b`にはポリシーを付けていないので、そちらに届いた分は、素通りして`200`になっていました。重みを外すと、10回とも同じ結果になりました。

ポリシーは、**通信が届く先のPod**に付きます。入口で`/a`を絞ったつもりでも、行き先が別のPodに変わると、そのPodのポリシーが効きます。ポリシーを付けるPodと、ルーティングの両方を見ないと、抜け道ができます。

## 他の防御との関係：WAFとNetworkPolicy

AuthorizationPolicyは、防御の1つの層です。ほかの層と、見ているものが違います。

![クライアントから、WAF、入口のEnvoy、NetworkPolicy、AuthorizationPolicyへと続く流れの図。WAFはリクエストの中身、NetworkPolicyはIPとポートとラベル、AuthorizationPolicyは誰が何をするかを見る。今回のクラスタにWAFはない](/images/istio-authorization-policy/layers.png)
*見ているものの違い（概念図）。人の絵は[Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）、PodはKubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

| | 見ているもの | 判定する所 | 防げるもの |
| --- | --- | --- | --- |
| WAF | リクエストの中身 | 入口 | 攻撃の形をした入力 |
| NetworkPolicy | IPアドレス、ポート、ラベル（TCP、UDP、SCTP） | ネットワークプラグイン（今回はCalico） | つながってはいけないPod同士の接続 |
| AuthorizationPolicy | 誰が（証明書の名前）、どのメソッドで、どのパスに | 対象のPodの横のEnvoy | 許していない相手や操作 |

### NetworkPolicyとの関係

NetworkPolicyは、Kubernetesの標準の仕組みです。IPアドレスやポートの単位で、通信を制限します。判定するのはEnvoyではなく、ネットワークプラグインです（Kubernetesの公式説明では、プラグインが対応している必要があります）。

AuthorizationPolicyとの違いを、建物でいうとこうなります。

| 仕組み | 建物でいうと |
| --- | --- |
| NetworkPolicy | **廊下**をつなぐかどうか。つながっていない部屋には、そもそも行けない |
| AuthorizationPolicy | 部屋の入口で、**社員証の持ち主**が許可リストに載っているかを見る |

2つは、どちらか1つを選ぶものではなく、**重ねて使う**ものです。Istioの公式のベストプラクティスにも、AuthorizationPolicyとNetworkPolicyを重ねる、という説明があります。たとえば、「`reviews`アプリの9080番ポートにだけ通信を許す」と決めておけば、あるPodが乗っ取られたり、クラスタに脆弱性があったりしても、攻撃者が進める範囲を狭められる、という考え方です。

NetworkPolicyの変更は、Istioのプロキシが持っている**既存の接続には、すぐ反映されない**ことがあります。公式の説明では、その場合はプロキシを再起動する必要があります。

### WAFとの違い

AuthorizationPolicyは、「誰が」「何を」を見ます。リクエストの**中身**は見ません。たとえば、許可された入口のEnvoyから、`GET /a`で攻撃の形の入力が来ても、AuthorizationPolicyは通します。中身を見て攻撃の形を止めるのは、WAFの役割です。逆に、WAFは入口にあるので、Pod同士の通信は見えません。

どれか1つでは足りないので、重ねて使います。

今回のクラスタにWAFはありません。NetworkPolicyも、今回は入れていません。この節は、一般的な役割の違いと公式の説明のまとめで、**WAFとNetworkPolicyは試していません**。

## 試していないこと

- `DENY`と`CUSTOM`のポリシー
- 送り元をnamespaceで指定する書き方
- `web`から`app-a`を呼ぶ通信
- NetworkPolicyとの組み合わせ（上の節は、公式の説明のまとめです）
- ambient方式

## まとめ

| | mTLS（`STRICT`） | AuthorizationPolicy |
| --- | --- | --- |
| 確かめること | 身分証があるか | 身分証の持ち主に、許可があるか |
| 断られたとき | 接続が切られる（`000`） | `403`が返る |
| 付ける場所 | namespace、またはPod | Pod（`selector`） |
| 今回確かめたこと | Envoyのない相手を断る | 許可リスト、`from`と`to`の組み合わせ、重みの抜け道 |

「身分証がある」ことと「通してよい」ことは別でした。許可のポリシーを作ると、載っていない相手が全員断られるので、最初は条件のないポリシーで全部を止めて、必要な相手だけを足す、という進め方が分かりやすかったです。

## 参考

- [Istio: Authorization Policy](https://istio.io/latest/docs/reference/config/security/authorization-policy/)
- [Istio: Security](https://istio.io/latest/docs/concepts/security/)
- [Istio: Authorization for HTTP traffic](https://istio.io/latest/docs/tasks/security/authorization/authz-http/)
- [Kubernetes: Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes Icons Set](https://github.com/kubernetes/community/tree/master/icons)（Apache-2.0 または CC-BY-4.0）
