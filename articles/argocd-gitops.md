---
title: "Argo CDで、Gitを「正」にする。手で変えると戻され、git revertで巻き戻せた"
emoji: "🐙"
type: "tech"
topics: ["kubernetes", "argocd", "gitops", "istio", "googlecloud"]
published: false
---

## はじめに

これまで、クラスタの設定は、YAMLを書いて`kubectl apply`で入れていました。動いてはいるのですが、あとで「今のクラスタは、Gitのどの版と同じなのか」が、自信を持って言えなくなります。誰かが手で直した所も、分かりません。

そこで、Argo CDを入れて、**Gitに書いた内容を、クラスタの「正」にする**ことを試しました。自作の小さなGoアプリと、すでに手で入れてあったIstioの設定を、Argo CDで配って、いじってみた記録です。

先に、結果をまとめます。

- Applicationを作ると、まず**OutOfSync**になる。`DIFF`で、Gitとクラスタの差が見える
- 手で`replicas`を変えても、Argo CDは気づく。`SELF HEAL`をオンにすると、**5秒後の確認では、もう戻っていた**
- Gitを変えてPRをマージすると、Podが自動で入れ替わる。入れ替えの間も、8秒おきのアクセスは**一度も失敗しなかった**
- 巻き戻すときは、画面のRollbackではなく、**Gitを`git revert`する**
- すでに手で入れてあったリソースは、作り直されずに、**目印が付くだけ**で引き取れた
- ただし、Argo CDが見張るのは**Gitに書いてある項目だけ**。書いていない設定は、手で足せてしまった

## Argo CDとは

**Gitに置いたYAMLと、クラスタの今の状態を見比べて、違っていたら直してくれる**ツールです。このやり方を、GitOpsと呼びます。

たとえるなら、倉庫の管理です。

- Git：正本の台帳（設計図）。「棚Aに箱を2つ置く」と書いてある
- クラスタ：現場の棚。今、実際に箱がいくつあるか
- Argo CD：台帳と棚を見比べて、違っていたら、台帳の通りに直す係

![Argo CDの部品の関係図。Gitから、Repo ServerがYAMLを取得し、App Controllerに渡す。App Controllerは、クラスタと見比べて、Syncで直す。利用者は、API Server（画面・CLIの窓口）を通じて確認する](/images/argocd-gitops/overview.png)
*Argo CDの部品（概念図）。Argoのアイコンは、Argoプロジェクトのロゴ（CNCF artwork）。Argoプロジェクト全体のロゴで、Argo CD専用ではありません。deployのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）。人の絵は[Twemoji](https://github.com/jdecked/twemoji)（CC-BY 4.0）*

部品は、次の3つです（`argocd`のnamespaceに、Podとして動きます）。

| 部品 | 役割 |
| --- | --- |
| Repo Server | Gitから、YAMLを取ってくる |
| Application Controller | Gitのものと、クラスタの今を見比べて、直す |
| API Server | 画面とCLIの窓口。GitHubのWebhookも、ここで受ける |

この3つが、GitHubとどうつながっているかを、図にしました。

![GitHubからクラスタまでの流れの図。Repo ServerがGitHubからYAMLを取得し、App Controllerに渡す。App Controllerは、クラスタと見比べて、Syncで直す。GitHubのWebhookは、API Serverが受け取り、App Controllerに確認の印を付ける](/images/argocd-gitops/github-to-cluster.png)
*GitHubからクラスタまでの流れ（概念図）。GitHubのアイコンは[simple-icons](https://github.com/simple-icons/simple-icons)。GitHubの商標です。Argoのアイコンは、Argoプロジェクトのロゴ（CNCF artwork）。Argoプロジェクト全体のロゴで、Argo CD専用ではありません。クラスタのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

- **取得**：GitHubから取りに行くのは、Repo Serverです。確認は、最大で約3分ごとです。公式ドキュメントに、「3分ごと」と書いたページと、「120秒に、最大60秒のばらつきを足して、最大3分」と書いたページがあり、どちらも上限は約3分です
- **Webhook**：GitHubに設定すると、変更のたびに、API Serverに連絡が届きます。連絡を受けたApplicationには「確認して」の印が付き、約3分を待たずに確認が始まります。Syncそのものではありません
- **任意**：Webhookは、設定しなくても、約3分ごとの確認で、変更は見つかります。公式ドキュメントに、Webhookは、この待ちをなくすためのものと書いてあります。設定したあとも、この確認が続くかどうかは、公式に明記がなく、未確認です

この記事では、**Application**というものを作ります。「このGitの、このフォルダを、このクラスタに配る」という、Argo CDへの注文書です。

## 検証した構成

Google CloudのVM 3台（コントロールプレーン1、ワーカー2）に、kubeadmでクラスタを作って試しました。

| 項目 | バージョン |
| --- | --- |
| Kubernetes | v1.37.3 |
| Argo CD | v3.6.7 |
| Istio | 1.32.1（サイドカー方式） |

配るアプリは、goroutineの勉強用に作った、Go製の小さなサーバ`hello-go`です（[リポジトリ](https://github.com/T-REX1996/k8s-kind-lab)の`apps/hello-go/`）。`/`にアクセスすると、環境変数で決めた`message`と`version`を返します。Podを2つ動かします。

## Argo CDを入れて、ブラウザで開く

公式の`install.yaml`を、`argocd`のnamespaceに入れました。

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
```

Podが全部`1/1 Running`になったら、画面に入ります。クラスタの外から直接は届かないので、コントロールプレーンのVMの中で`kubectl port-forward`を動かして、手元のMacから、SSHのトンネルでつなぎました。

```bash
# VMの中で
kubectl port-forward svc/argocd-server -n argocd 8080:443

# 手元のMacから（8080番をVMにつなぐ）
ssh -L 8080:localhost:8080 <VMに入るための指定>
```

ブラウザで`https://localhost:8080`を開くと、ログイン画面が出ます。証明書は自己署名なので、警告が出ます。

![Argo CDのログイン画面](/images/argocd-gitops/ui-login.png)
*ログイン画面*

初期パスワードは、`argocd-initial-admin-secret`というSecretに入っています（base64なので、デコードして使います）。ログインすると、まだ何もない画面が出ます。

![Applicationが1つもない、Argo CDの画面](/images/argocd-gitops/ui-empty.png)
*Applicationがない状態*

## Applicationを作ると、OutOfSyncになる

`+ NEW APP`から、Applicationを作りました。

![Applicationを作る入力画面](/images/argocd-gitops/app-form.png)
*入力した内容（`hello-go`）*

| 項目 | 入れた値 |
| --- | --- |
| Application Name | `hello-go` |
| Repository URL | このリポジトリ |
| Revision | `HEAD` |
| Path | `manifests/60-argocd/hello-go` |
| 送り先 | このクラスタ（in-cluster）、namespaceは`hello-go` |
| SYNC POLICY | `Manual`（手動） |
| AUTO-CREATE NAMESPACE | チェックした |

作った直後の状態は、`OutOfSync`と`Missing`でした。

![作成直後のApplicationのカード。OutOfSyncと表示されている](/images/argocd-gitops/app-created.png)
*作成直後。Gitには「ある」のに、クラスタには「ない」*

クラスタには、まだ何もありません。Gitには「あるべき姿」が書いてあるので、**差がある**（`OutOfSync`）と判断されています。`REFRESH`を押すと、Gitの最新を取りに行きます。

![REFRESH後のカード。OutOfSyncとMissing](/images/argocd-gitops/app-outofsync.png)
*`REFRESH`のあと*

詳細画面には、DeploymentとServiceが、ツリー状に並びます。

![Applicationの詳細画面。DeploymentとServiceが、OutOfSyncとして並んでいる](/images/argocd-gitops/app-detail-outofsync.png)
*詳細画面のツリー図*

`DIFF`を押すと、Gitの内容（あるべき姿）と、クラスタの今の差が見えます。

![DIFFの画面。クラスタ側は空で、Git側にDeploymentの内容がある](/images/argocd-gitops/app-diff.png)
*`DIFF`。クラスタ側は空*

ここで、「何が起きるか」を、先に見られるのが、`kubectl apply`との大きな違いだと感じました。

この見比べを、図にしました。

![Argo CDが見比べる材料の図。目標の状態（Gitのファイルを展開した結果）と、今の状態（クラスタ）を、Controllerが比較する。同じならSynced、違えばOutOfSync。前回applyした記録と、tracking-idの印も使う](/images/argocd-gitops/compare-target-live.png)
*何と何を見比べるか（概念図）。Argoのアイコンは、Argoプロジェクトのロゴ（CNCF artwork）。Argoプロジェクト全体のロゴで、Argo CD専用ではありません。クラスタとtracking-idのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）。tracking-idの絵は、Deploymentのアイコンで代用しています*

- 目標の状態：Gitのファイルそのものではなく、Repo Serverが展開した結果です
- 今の状態：クラスタの中にある、今のリソースです
- 比較：Controllerが行います。同じなら`Synced`、違えば`OutOfSync`です。既定では、前回`apply`した記録（`last-applied`）も使う、3つの材料の比較です。公式ドキュメントのdiff-strategiesに書いてあります
- `tracking-id`：リソースに付く`argocd.argoproj.io/tracking-id`という印（annotation）で、どのApplicationの持ち物かを示します

冒頭のまとめにある「Gitに書いていない項目は、戻らない」は、実機で見た動きです。理由が、この比較の仕組みによるものかどうかは、公式ドキュメントに明記が見つからず、未確認です。

## Syncすると、Gitの通りに作られる

`SYNC`を押すと、パネルが開きます。

![Syncのパネル。適用するリソースにチェックが入っている](/images/argocd-gitops/app-sync-panel.png)
*Syncのパネル。`PRUNE`（Gitから消したものを、クラスタからも消す）は、チェックしなかった*

`SYNCHRONIZE`を押すと、DeploymentとServiceが作られ、Podが立ち上がります。

![Sync直後。Progressingの表示](/images/argocd-gitops/app-synced.png)
*Sync直後。`Synced`でも、Podが起動するまでは`Progressing`*

![Syncの完了。HealthyとSynced](/images/argocd-gitops/app-healthy.png)
*`Healthy`と`Synced`*

`Synced`は「Gitと同じ」、`Healthy`は「動いている」という、別々の意味です。この2つは、このあとも、何度も別々に動きます。

クラスタの中から、Serviceにアクセスして、確かめました。

```text
$ curl -s <ServiceのClusterIP>/
message: hello from Argo CD
version: v1
```

YAMLの`env`に書いた値が、そのまま返っています。

## 手で変えると、見つけてくれる

ここから、いじわるをします。Argo CDを通さずに、`kubectl`で、Podの数を2から5に変えました。

```bash
kubectl scale deployment hello-go -n hello-go --replicas=5
```

Gitには`replicas: 2`と書いてあります。しばらくして画面を見ると、`OutOfSync`（黄色）になっていました。`Healthy`のままです。Podは5つ、元気に動いているからです。

![手で変えたあとのツリー図。SYNC STATUSがOutOfSyncになっている](/images/argocd-gitops/app-drift-outofsync.png)
*`Synced`が`OutOfSync`に。Deploymentだけが黄色で、Serviceは緑のまま*

`DIFF`を見ると、違いは1行だけでした。

![DIFFの画面。replicasが、クラスタは5、Gitは2](/images/argocd-gitops/app-drift-diff.png)
*左がクラスタの今（`replicas: 5`）、右がGitのあるべき姿（`replicas: 2`）*

`status`など、Kubernetesが自動で書く部分は、比べていません。見比べるのは、人が書いた部分です。

`Auto sync is not enabled.`（自動Syncがオフ）なので、この時点では、Argo CDは見つけるだけで、直しません。`SYNC`を押すと、2に戻りました。

![Sync後、Syncedに戻った画面](/images/argocd-gitops/app-resynced.png)
*手動でSyncして、`Synced`に戻った*

手で変えた内容は、あとで誰も覚えていないことがあります。**`OutOfSync`として一覧に出る**のは、ありがたいと思いました。

## SELF HEALで、自動で戻る

次に、Applicationの設定で、`ENABLE AUTO-SYNC`と`SELF HEAL`をオンにしました（`PRUNE`はオフのまま）。

![SYNC POLICYの画面。ENABLE AUTO-SYNCとSELF HEALにチェックが入っている](/images/argocd-gitops/app-sync-policy.png)
*`AUTO-SYNC`と`SELF HEAL`をオン*

もう一度、`replicas`を5に変えて、5秒おきに値を見ました。

```text
03:10:08 replicas=5    ← 手で変えた直後
03:10:13 replicas=2    ← 5秒後には、もう戻っている
```

`SYNC`は押していません。**クラスタを手で変えても、意味がなくなります**。変えたいときは、Gitを変えるしかありません。

緊急で、素早くPodを増やしたいときにも、戻されます。運用のルールは、決めておく必要があると思います。

## Gitを変えると、入れ替わる

今度は、Gitの側を変えます。`deployment.yaml`の環境変数`VERSION`を`v1`から`v2`に、`MESSAGE`も少し変えて、PRを出してマージしました。イメージは、そのままです。

マージの時刻と、切り替わりの時刻は、次のとおりでした。

```text
03:11:33  PRをマージ
03:14:33  入れ替え開始
03:14:41  version: v2 に
```

約3分後です。Argo CDは、Gitを一定の間隔で見に行くので、マージから反映までは、待ちが出ます。画面の`REFRESH`を押せば、すぐに取りに行きます。

入れ替えの最中を、8秒おきにアクセスして、記録しました。

```text
03:14:25 version: v1  | 古いReplicaSet 2/2
03:14:33 version: v1  | 古い 2/2、新しい 1/0   ← 入れ替え開始
03:14:41 version: v2  | 古い 0/0、新しい 2/2   ← 完了
```

どの行も、`curl`の結果がちゃんと出ています。**入れ替えの間、アクセスは1回も失敗しませんでした**。新しいPodが`Ready`になってから、古いPodを止めるからです（Rolling Update）。

古いReplicaSetは、`0/0`で残ります。これが、巻き戻しのときに使われます。

ここで、疑問が出ました。入れ替えは、`kubectl rollout`のようなコマンドで起きているのか、という疑問です。

- Argo CDのSyncがするのは、Deploymentの中身を、Gitの通りに書き換えることです。既定では、`kubectl apply`と同じ方式で、クラスタのAPI Serverに渡します（公式ドキュメントのsync-optionsに書いてあります）。`rollout`は呼びません
- Podを入れ替えているのは、Kubernetes自身です。Deploymentが書き換わると、新しいReplicaSetを作り、古い方を減らしながら、新しい方を増やします（Rolling Update。Deploymentの公式ドキュメントに書いてあります）。この動きは、上の記録とも合っています。入れ替えが起きるのは、Podのテンプレート（`.spec.template`）が変わったときだけで、`replicas`を変えるだけでは、入れ替えにならない、とも書いてあります（この部分は、ページの一部を要約で読んだだけで、確認が十分ではありません）
- `kubectl rollout`は、入れ替えの状態や履歴を見たり、手で戻したりするためのコマンドです。Argo CDの反映には、使われていません

たとえるなら、Argo CDは、注文書（Deployment）を書き換える係です。書き換わった注文書を見て、箱を入れ替えるのは、倉庫の作業員（Kubernetes）です。

ここまでの「手で変えたとき」と「Gitを変えたとき」を、図で並べました。

![手で変えたときと、Gitを変えたときの流れの比較図。Aは、kubectlで変更するとOutOfSyncになり、SELF HEALが有効ならSyncして、Syncedに戻る。Bは、Gitを変えてマージすると、約3分ごとの取得（Webhookなら早まる）で見つかり、展開して比較し、違えばOutOfSync、自動Syncが有効ならそのまま反映されてSyncedになる](/images/argocd-gitops/manual-vs-git.png)
*手で変えたときと、Gitを変えたときの違い（簡略図）。Argo CDの内部の順序を、厳密に表したものではありません*

- A（手で変えた）：クラスタの変更は、Controllerが見張っています。公式ドキュメントに、Kubernetesの監視（watch）APIを使うと書いてあります。既定では、手の変更は自動Syncの引き金になりません。`SELF HEAL`を有効にすると、戻ります
- B（Gitを変えた）：Gitの変更は、約3分ごとの確認で見つかります。Webhookを設定すると、待ちが短くなります。この記事では、マージの約3分後でした
- 手で変えてから`OutOfSync`になるまでの時間は、公式ドキュメントに書いていないので、未確認です

## 巻き戻しは、Gitを戻す

Argo CDの画面には、`HISTORY AND ROLLBACK`があります。ただ、自動Syncがオンのときは、画面のRollbackは使えない仕様だと理解しています（この環境で、押して試したわけではありません）。戻しても、Gitの内容に、すぐ戻されてしまうからです。

GitOpsでの巻き戻しは、**Gitの側を戻す**ことになります。`git revert`で、さきほどのPRを打ち消して、PRを出してマージしました。

```text
03:21:38  revertのPRをマージ
03:22:26  version: v1 に戻った
```

今度は、約1分弱でした（確認の間隔のどこに当たるかで、ばらつきます）。

ツリー図を見ると、ReplicaSetが2つ残っています。

![ツリー図。ReplicaSetが2つあり、rev:3とrev:2](/images/argocd-gitops/app-replicasets.png)
*v1のReplicaSet（`rev:3`）と、v2のReplicaSet（`rev:2`）*

巻き戻しのとき、**新しいReplicaSetは作られず、残っていた古いものが再利用**されました（`5447778576`が`rev:3`になっています）。

履歴の画面には、PRごとに、Syncが並びます。

![HISTORY AND ROLLBACKの画面。PR 5とPR 4のSyncが並ぶ](/images/argocd-gitops/app-history.png)
*`Initiated by: automated sync policy`。人が押さずに、自動Syncが実行した*

**誰が、いつ、どのコミットを配ったか**が、Gitの履歴と1対1で残ります。

## すでにあるものを、引き取る

最後に、これまで手で`kubectl apply`していた、Istioの設定を、Argo CDに任せます。Gateway、VirtualService、AuthorizationPolicy 2つ、PeerAuthentication、Telemetryの、6つです。

`istio-config`というApplicationを、同じ手順で作りました（Pathは`manifests/50-istio`、namespaceは空にして、YAML側の`namespace`に従わせました）。

作ってみると、**6つすべて**が`OutOfSync`でした。

![istio-configのツリー図。6つのリソースがすべてOutOfSync](/images/argocd-gitops/app-istio-outofsync.png)
*すでにクラスタにある（`13 days`などの表示）のに、`OutOfSync`*

リソースは、クラスタに、すでにあります。`Missing`ではありません。`DIFF`を見ると、違いは、**1行だけ**でした。

![DIFFの画面。argocd.argoproj.io/tracking-idの1行だけが、緑で追加されている](/images/argocd-gitops/app-istio-diff.png)
*差は`argocd.argoproj.io/tracking-id`の1行だけ。中身（`spec`）は同じ*

この`tracking-id`は、Argo CDが付ける、**「このApplicationの持ち物です」という目印**です。中身は同じで、目印がないだけです。6つすべて、同じでした。

このまま`SYNC`を押すと、目印が付くだけです。

![Sync後のツリー図。6つすべてSynced](/images/argocd-gitops/app-istio-synced.png)
*Sync後。リソースの年齢（`13 days`など）は、そのまま。作り直されていない*

Istioの通信は、途切れませんでした。**手で入れてあったものを、作り直さずに、Gitの管理に引き取れる**のは、既存のクラスタに導入するときに、安心できる点だと思います。

## つまずいたこと

`istio-config`でも、自動SyncとSELF HEALをオンにして、`Telemetry`に、Gitにない項目`disabled: true`を、手で足してみました。すると、**戻りませんでした**。30秒たっても、`Synced`のままです。

Argo CDが見張るのは、**Gitに書いてある項目だけ**でした。Gitが決めていないところは、人の自由、という扱いです。

一方、`Telemetry`ごと消したときは、数秒で作り直されました。`AGE`が4秒と出て、`uid`も変わっていたので、新しく作り直されたと分かります。

| 試したこと | 結果 |
| --- | --- |
| Gitが決めている項目（`replicas`）を変えた | 戻った |
| Gitにない項目を足した | 戻らない |
| Gitにあるリソースを消した | 作り直された |

「Gitが正」と言っても、**Gitに書いたことだけが、守られる**のだと分かりました。

## まとめ

- Argo CDは、**Gitを「正」にして、クラスタを見張る**。差があれば`OutOfSync`で教えてくれて、`DIFF`で見られる
- `SELF HEAL`をオンにすると、**手で変えても、5秒後の確認では、もう戻っていた**
- Gitを変えると、自動で入れ替わる。**入れ替えの間、アクセスは途切れなかった**
- 巻き戻しは、Gitを戻す。履歴は、Gitと1対1で残る
- すでにあるものは、目印が付くだけで、引き取れる
- ただし、**Gitに書いてある項目しか、守られない**

次は、Argo CD自身を、Helmで、このリポジトリから管理してみます。

## 参考

- [Argo CD 公式ドキュメント](https://argo-cd.readthedocs.io/)
- [前の記事：AuthorizationPolicyで、Podへの通信を「誰が・何を」で絞る](https://zenn.dev/ukrocksre/articles/istio-authorization-policy)
