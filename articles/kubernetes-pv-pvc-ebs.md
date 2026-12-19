---
title: "なぜRedisを置くのか。PVC・PV・ディスクの関係を原理から整理する"
emoji: "🗄️"
type: "tech"
topics: ["kubernetes", "redis", "googlecloud", "gke", "storage"]
published: true
---

## はじめに

自分で組んだKubernetesのクラスタでRedisを動かしていて、疑問がいくつも出てきました。

- そもそも、なぜRedisが必要なのか
- PVCとRedisは、セットで考えるものなのか
- クラウドに任せる場合は、どういう形になるのか

手順を覚えるだけでは答えられなかったので、原理から整理します。クラスタはGoogle CloudのVMにkubeadmで作ったものです。手を動かして確かめたのはこのクラスタで、GKEとMemorystoreの部分は公式ドキュメントをもとにしています。

## なぜRedisが必要なのか

作っているのは、文章を送ると、vLLM（LLMを動かすサーバー）が要約して返すシステムです。LLMの応答には時間がかかるので、受け付ける係（API）と作業する係（ワーカ）を分けます。

![APIがRedisに依頼を積み、ワーカがRedisから取り出してvLLMに要約を頼む流れの図。ワーカはこれから作る](/images/kubernetes-pv-pvc-ebs/why-redis.png)
*目指している形（ワーカは未作成）。アイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

クリーニング店にたとえると、APIは受付、ワーカは職人、Redisは依頼書を順番に並べる預かり棚です。受付は番号札を渡して、すぐ次のお客さんに対応できます。

依頼をAPIのメモリに持たせると、次の点で困ります。

| 困ること | Redisを間に置くと |
| --- | --- |
| APIのPodが消えると、依頼も消える | 依頼はAPIの外にある |
| APIを2個にすると、依頼が別々に散らばる | どのPodも同じRedisを見る |
| ワーカは別のPodなので、APIのメモリを読めない | ネットワーク越しに取り出せる |
| どれから処理するかを管理する必要がある | リストで順番に並ぶ |

今回確かめたのは、APIがRedisに依頼を積むところまでです。手元のDockerで、`POST`すると`202`と番号が返り、状態は`queued`になりました。

順番待ちを管理できれば、Redisでなくても構いません。クラウドのPub/Subや、PostgreSQLを列として使う方法もあります。今回は、列の動きを自分の目で確かめやすいRedisを選びました。

## 出発点は「データは、どこにあって、いつ消えるか」

データの置き場所には、それぞれ寿命があります。

| 置き場所 | 消えるとき |
| --- | --- |
| プロセスのメモリ | プログラムが止まったとき |
| コンテナの中のファイル | コンテナが作り直されたとき |
| Podの外のディスク | ディスクを消すか、壊れたとき |

Podは、作り直されることを前提にした入れ物です。失って困るデータは、Podより寿命の長い場所に置く必要があります。PVC、PVと、その先のディスクは、そのための仕組みです。

## 登場するものは、役割が違う

| もの | 役割 | 身近なたとえ |
| --- | --- | --- |
| Redis | データを扱う**プログラム** | 倉庫の受付係 |
| ディスク（Persistent Diskなど） | データの**置き場所** | 倉庫 |
| PV | 置き場所についての**記録** | 倉庫の台帳の1行 |
| PVC | 置き場所が欲しいという**申込** | 利用申請書 |

Redisは、順番待ちの列を管理するといった仕事をします。ディスクは、置くことしかできません。そのため、**ディスクがあってもRedisの代わりにはなりません**。

## 全体の通り道

![アプリのPodがlpushし、Redisのpodが/dataに記録を書き、PVCとPVを通ってworker-1の/mnt/redisに残る流れの図](/images/kubernetes-pv-pvc-ebs/data-path.png)
*データの通り道（簡略図）。Podなどのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

Redisは、データをメモリで扱います。ディスクに残るのは、Redisが`/data`に記録を書くからです。PVCとPVは、その`/data`を、Podの外の置き場所につなぎます。

つまり、データを残すには、次の2つが両方必要です。

1. Redisが、ディスクに記録を書く設定になっている
2. 書いた先が、Podの外にある

## 手元で壊して確かめる

Kubernetes v1.37.3、Redis 8.12.2（`redis:8.12.2-alpine`）を使いました。クラスタは、Google CloudのVMにkubeadmで作ったものです。

### ボリュームなしでPodを消す

最初は、ボリュームを指定せずにRedisを動かしました。列に`job-2`を残してPodを削除すると、代わりのPodの列は空でした。

### PVとPVCを用意する

このクラスタには、ディスクを自動で作る仕組みがありません。そこで、ノードのディレクトリ`/mnt/redis`を使う`local`ボリュームのPVを、手で書きました。

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: redis-data-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  local:
    path: /mnt/redis
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: workload
              operator: In
              values:
                - app
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-data
  namespace: app
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-storage
  resources:
    requests:
      storage: 1Gi
```

RedisのDeploymentには、次の部分を足しました（抜粋）。

```yaml
      containers:
        - name: redis
          image: redis:8.12.2-alpine
          args: ["redis-server", "--appendonly", "yes"]
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: redis-data
```

`--appendonly yes`は、書き込みの操作をファイルに記録する設定（AOF）です。

適用した直後は、PVが`Available`、PVCが`Pending`でした。使うPodができるまで待つ指定（`WaitForFirstConsumer`）のためで、エラーではありません。Podが使い始めると、両方が`Bound`になりました。

### もう一度、壊してみる

![ボリュームなしではPodを作り直すとjob-2が消え、PVCありではPodの外に残ったjob-3を新しいPodが読める図](/images/kubernetes-pv-pvc-ebs/pod-delete.png)
*Podを削除したときの違い。Podなどのアイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）*

| 条件 | 操作 | 結果 |
| --- | --- | --- |
| ボリュームなし | Podを削除 | `job-2`が消えた |
| PVCあり | VMを停止して起動 | `job-3`が残った |
| PVCあり | Podを削除 | `job-3`が残った |

ノードの`/mnt/redis`には、`appendonlydir`と`dump.rdb`ができていました。コンテナの`/data`に書いたものが、ノードのファイルになっています。

## PVとPVCを分ける理由

Podには「`redis-data`というPVCを使う」とだけ書きます。実際の場所を知っているのは、PVだけです。

![PodはclaimNameでPVCを指し、PVCのvolumeNameとPVのclaimRefが互いを指し、PVがlocal.pathでディレクトリを指す図。GKEではvolumeHandleでPersistent Diskを指す](/images/kubernetes-pv-pvc-ebs/refs.png)
*どの項目が何を指すか。アイコンは、Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）と、Google Cloudの公式の分類アイコン*

| 番号 | 項目 | 誰が書くか | 指すもの |
| --- | --- | --- | --- |
| ① | Podの`claimName` | アプリを作る人 | PVC |
| ② | PVCの`volumeName` | 結びつくときにKubernetes | PV |
| ③ | PVの`claimRef` | 結びつくときにKubernetes | PVC |
| ④ | PVの`local.path` | 置き場所を用意する人 | ディレクトリ |

②と③は、今回のYAMLには書いていません。結びついたときに、Kubernetesが書き込みます。

アプリを作る人は「1Gi欲しい」と書き、置き場所を用意する側が「どこか」を決めます。置き場所がディレクトリからPersistent Diskに変わっても、Podの`claimName`は同じままです。

結びつきは、PVの`claimRef`にPVCの名前と固有IDが記録される形で残ります。借りる側がPVCで、1つのPVに結びつくPVCは1つだけです。

## 「残る」には範囲がある

PVCを付ければ何でも安全、ではありません。

| 起きること | 今回の構成 |
| --- | --- |
| Podが消える | 残る |
| VMを停止して起動する | 残る |
| ノードのディスクが壊れる、VMを作り直す | 失われる |
| 書き込んだ直後に、電源が落ちる | 直前の分が失われる可能性がある |
| 列から`rpop`した直後に、処理する側が止まる | そのジョブは失われる |

4行目は、AOFがディスクに確定する間隔によるものです。既定は1秒ごとで、Redisのドキュメントでは、失うのは1秒分の書き込みまでと説明されています。5行目は保存場所の問題ではなく、取り出し方の問題です。

## PVCとRedisは、セットではない

決め手は「そのデータが消えたら困るか」です。

| Redisの使い方 | 消えたら | PVC |
| --- | --- | --- |
| ジョブの列 | 受け付けた依頼がなくなる | 要る |
| キャッシュ | 作り直せる。最初だけ遅くなる | 要らないことが多い |

反対に、PVCはRedis専用でもありません。同じクラスタでは、vLLMがダウンロードしたモデルもPVCに置いています。

## クラウドに任せる場合

大きく2つの形があります。違いは、Redisがクラスタの中にあるか、外にあるかです。

![形1はGKEのアプリのPodが外のMemorystoreに接続する。形2はGKEの中のRedisのPodがPVCを通ってPersistent Diskに書く図](/images/kubernetes-pv-pvc-ebs/gcp-two.png)
*2つの形（概念図）。Kubernetesの公式アイコン（Apache-2.0またはCC-BY-4.0）と、Google Cloudの公式の分類アイコン（DatabasesとStorage）*

### 形1: GKE + Memorystore

Memorystore for Redisは、置き場所まで含めてGoogle Cloudが管理するサービスです。PVもPVCも作らず、アプリは接続先を指定するだけです。

データを守る方法は、サービスの機能として用意されています。Standard Tierは、レプリカへの複製と自動の切り替えを備えます。ただし複製は非同期で、レプリカが遅れることがあります。RDBスナップショットを有効にすると、最新のスナップショットから復元できます。その後の書き込みは含まれません。

### 形2: GKE + Persistent Disk

手元で作った構成の、`/mnt/redis`がPersistent Diskに替わる形です。GKEには`standard-rwo`というStorageClassがあり、PVCを作ると、Persistent DiskとPVが自動で作られます。これを動的プロビジョニングと呼びます。

次のYAMLは、公式ドキュメントをもとにしたイメージです。

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-data
  namespace: app
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard-rwo
  resources:
    requests:
      storage: 10Gi
```

手元のPVCと比べると、主な違いは`storageClassName`です。PVは自分で書きません。

注意点は2つあります。

- ゾーンのPersistent Diskは、同じゾーンのノードでしか使えません。ゾーン全体の障害には、これだけでは耐えられません。
- `standard-rwo`で作られるPVは、削除の方針が`Delete`です。PVCを消すと、ディスクとデータも消えます。残したい場合は、`reclaimPolicy: Retain`のStorageClassを用意します。残ったディスクは料金がかかるので、不要になったら自分で消します。

今回のようにkubeadmで作ったクラスタでPersistent Diskを使うには、ドライバー（`pd.csi.storage.gke.io`）の導入と権限の設定が必要です。

### どちらを選ぶか

| 状況 | 向く形 |
| --- | --- |
| 運用の手間を減らしたい | Memorystore |
| 仕組みを学びたい、設定を細かく決めたい | Persistent Disk |

### AWSの場合の対応

考え方は同じで、名前が変わります。

| Google Cloud | AWS |
| --- | --- |
| GKE | EKS |
| Persistent Disk | EBS |
| Memorystore | ElastiCache |

## まとめ

- Redisは、受け付ける係と作業する係の間で、依頼を順番に持つ役です。ディスクは置き場所で、Redisの代わりにはなりません。
- データを残すには、Redisがディスクに書くことと、書いた先がPodの外にあることの両方が必要です。
- PVCは申込、PVは置き場所の記録です。Podは置き場所を知らないまま、同じ書き方で使えます。
- 「残る」範囲には限りがあり、何に耐えたいかで構成を選びます。

## 参考

- [Persistent Volumes（Kubernetes）](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes（Kubernetes）](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [PersistentVolumeとStorageClass（GKE）](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/persistent-volumes)
- [Compute Engine Persistent Disk CSIドライバー（GKE）](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/gce-pd-csi-driver)
- [高可用性（Memorystore for Redis）](https://docs.cloud.google.com/memorystore/docs/redis/high-availability-for-memorystore-for-redis)
- [RDBスナップショット（Memorystore for Redis）](https://docs.cloud.google.com/memorystore/docs/redis/about-rdb-snapshots)
