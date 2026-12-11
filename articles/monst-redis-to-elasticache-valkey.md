---
title: "モンストのデータセンターの Redis を Amazon ElastiCache (Valkey) に移行した話"
emoji: "🧰"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["AWS", "ElastiCache", "Valkey", "Redis", "Resque"]
published: true
published_at: 2026-12-13 00:00
publication_name: "mixi"
---
:::message
この記事は [MIXI DEVELOPERS Advent Calendar 2026](https://qiita.com/advent-calendar/2026/mixi) の13日目の記事です。
:::

## はじめに

[モンスターストライク (モンスト)](https://www.monster-strike.com/) ではサーバーをオンプレミスのデータセンターから AWS へ移行しています。

モンストのサーバーが利用している Redis もデータセンターのサーバーインスタンス上に立っていましたが、これを 2026年夏頃に Amazon ElastiCache (Valkey) へ移行しました。本記事では、この移行の計画から、移行中に発生した問題とその対応などを紹介します。

## 移行前

ElastiCache へ移行する前の Redis の用途やサーバー構成について説明します。

### Redis の用途と構成

モンストのサーバーでは、[Resque](https://github.com/resque/resque) によるジョブキューのバックエンドとして Redis を使っています。実績集計や達成報酬の付与といった、リクエスト処理の中で同期的に終わらせなくてよい処理を Resque の job として enqueue し、Resque worker サーバー群がそれを dequeue して処理する構成になっています。

移行前は、データセンター内に構築した Redis（以下 DC Redis）を複数台使っていました。物理サーバー1台あたり複数の Redis プロセス（複数 port、[ポート](#ポート) で後述）を起動しており、全体ではそれらすべての Redis プロセスに対して job を分散させていました。

### A10 ロードバランサ

A10 は、[A10 Networks](https://www.a10networks.com/) 社が提供するロードバランサ（ADC: [Application Delivery Controller](https://en.wikipedia.org/wiki/Application_delivery_controller)）です。データセンター内に物理／仮想アプライアンスとして設置する、いわゆるハードウェアロードバランサの一種で、モンストのデータセンター環境では以前から各種バックエンドの負荷分散に利用してきました。

モンストでは、 アプリケーションサーバー (App) のロードバランサとしてだけではなく、 DC Redis への enqueue 側の負荷分散にも、この A10 を使っていました。App サーバーは A10 の VIP（Virtual IP、A10 が公開する仮想的な接続先アドレス）に対して接続し、A10 が背後の DC Redis の各プロセスへ振り分ける構成になっていました。図にすると次のような構成です。

```mermaid
flowchart LR
  Client["ユーザー端末<br>（モンストアプリ）"]

  A10App["A10 LB<br>（App 用 VIP）"]

  subgraph AppGroup["App サーバー群（複数台）"]
    direction LR
    App1[App]
    App2[App]
    App3[App]
    AppEtc[...]
  end

  A10["A10 LB<br>（Redis 用 VIP）"]

  subgraph H1[DC Redis ホスト]
    direction TB
    P1["Redis プロセス"]
    P2["Redis プロセス"]
    P3[...]
  end

  subgraph H2[DC Redis ホスト]
    direction TB
    P4["Redis プロセス"]
    P5["Redis プロセス"]
    P6[...]
  end

  subgraph H3["DC Redis ホスト ..."]
    direction TB
    P7[...]
  end

  subgraph BatchGroup["Resque worker サーバー群（複数台）"]
    direction LR
    Batch1[Resque worker]
    Batch2[Resque worker]
    Batch3[Resque worker]
    BatchEtc[...]
  end

  Client -- リクエスト --> A10App
  A10App --> AppGroup
  AppGroup -- enqueue --> A10
  A10 --> P1
  A10 --> P2
  A10 --> P3
  A10 --> P4
  A10 --> P5
  A10 --> P6
  A10 --> P7
  P1 -- dequeue --> BatchGroup
  P2 -- dequeue --> BatchGroup
  P3 -- dequeue --> BatchGroup
  P4 -- dequeue --> BatchGroup
  P5 -- dequeue --> BatchGroup
  P6 -- dequeue --> BatchGroup
  P7 -- dequeue --> BatchGroup
```

## 計画

移行前のインフラ構成について以上のように調べたのち、どのようにして AWS へ移行するかを計画しました。

### ElastiCache

AWS へ移行する際は、セルフマネージドの Redis を運用し続けるのではなく、[Amazon ElastiCache](https://aws.amazon.com/elasticache/) のようなフルマネージドサービスに寄せることにしました。一番の目的は耐障害性の確保です。移行前のオンプレ環境では、DC Redis に万が一障害が発生しても、自動で復旧する方法を用意できていませんでした[^1]。ElastiCache では複数台のノードを用意してレプリケーションを張ることでホットスタンバイを用意でき、ノード障害時のフェイルオーバーも自動で実施される[^2]ため、これらのリスクを解消できると判断しました。

なお、ElastiCache のノードを複数台用意すると2台目以降はリードレプリカとして使うことができますが、モンストの Redis はもっぱら Resque のジョブキューイングにのみ使うため、リードレプリカへのアクセスは行われずホットスタンバイの用途にのみ使います。

[^1]: DC Redis ではホットスタンバイなレプリケーションは用意してあったのですが、障害発生時のオペレーションは手動で行なう必要がありました。
[^2]: フェイルオーバー時は実測値でおよそ30秒程度のダウンタイムが発生することがわかっています。DC Redis では手動でオペレーションする必要があったのと比べると大きな改善と言えます。

ElastiCache のエンジンとしては [Valkey](https://valkey.io/) を採用しました。[AWS の料金ページ](https://aws.amazon.com/jp/elasticache/pricing/)によれば、ElastiCache for Valkey は ElastiCache for Redis OSS と比べて料金が2割ほど安く、また検証の結果容易に移行できたことから採用することにしました。

移行にあたっては、ElastiCache を採用してもパフォーマンス上問題ないことを事前に検証しています。[redis-benchmark](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/) を使い、本番の Resque のトラフィック（`rpush` / `lpop`）を模した負荷を ElastiCache に対してかけ、想定される最大負荷を十分に上回る性能が出ることを確認しました。

### LB と DNS ラウンドロビン

Resque は [Redis Cluster mode](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)（[Valkey Cluster mode](https://valkey.io/topics/cluster-tutorial/)）のようなクラスタ機能には対応しておらず、複数ノードにまたがるシャーディングをクライアント側で扱えません（[resque/resque#1301](https://github.com/resque/resque/issues/1301)）。そのため、単一の [cluster mode](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Replication.Redis-RedisCluster.html) な ElastiCache を使う構成にはできず、cluster mode を無効化した ElastiCache を複数台用意し、それぞれを独立した接続先として扱う方式を取るしかありませんでした。後述するキャパシティプランニングの結果からも、同時接続数などの面で1台の ElastiCache だけでは足りず、複数台の ElastiCache が必要になることがわかっていました。

複数台の ElastiCache を使うためには、DC Redis のときと同様に、enqueue 側の負荷分散の仕組みを用意する必要があります。候補として次の3方式を比較しました。

- **[NLB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)**: スケールせずとも高いスループットを処理できる利点がある一方、NLB の配下には IP アドレスまたは EC2 インスタンスしか登録できず、ドメイン名でエンドポイントを発行する ElastiCache とは相性が良くありませんでした
- **[HAProxy](https://www.haproxy.org/) などのプロキシ**: プロキシ自体をロードバランサとして使う実績はあるものの、プロキシのインフラ管理を別途行わないといけない点が課題でした
- **DNS（ラウンドロビン）**: サービスイン/サービスアウトの反映が即時ではないものの、LB そのものがボトルネックにならずにラウンドロビンできます

最終的に DNS ラウンドロビン方式を採用し、[Route 53](https://aws.amazon.com/route53/) のレコードで DC Redis と ElastiCache への向き先を制御する方針としました。

なお、ここで言う「DNS ラウンドロビン」は、[RFC 1794](https://www.rfc-editor.org/info/rfc1794/) で定義されているような、1つの A レコードに複数の IP アドレスを設定して名前解決のたびに応答順を入れ替える方式そのものではなく、[Route 53 の Weighted Routing（加重ルーティング）](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-weighted.html)を使っています。RFC 1794 の DNS ラウンドロビンは A レコードでのみ利用でき、ElastiCache のようにドメイン名（CNAME）でエンドポイントが発行されるサービスには使えません。そのため、CNAME レコードに対しても重み付けで応答先を振り分けられる Route 53 の Weighted Routing を採用し、DC Redis と ElastiCache のそれぞれの CNAME に重みを設定することで、実質的な DNS ラウンドロビンを実現しています。

この構成でフェイルオーバー試験も行いました。ElastiCache を単一クラスタで構成した場合は自動フェイルオーバーの間に一時的なエラーが発生する一方、複数クラスタと DNS ラウンドロビンを組み合わせた構成にすることでエラーなく切り替えられることを確認しています。さらに、Resque worker 側の再接続設定を調整することで、フェイルオーバー時のエラーをゼロにできることも確認できました。

移行は以下のようにメンテなしのオンライン移行として段階的に進めました。

1. DNS レコードを DC Redis 向けの DNS ラウンドロビン構成に変更し、まず「DNS ラウンドロビンに切り替えても何も起きない」ことを確認する
2. ElastiCache を 1 クラスタだけ追加し、Route 53 の Weighted Routing で ElastiCache へ流す比率をごく小さい値から始め、問題がないことを確認しながら比率を上げていく
3. 問題なければ、残りの ElastiCache クラスタを、Resque worker サーバーの負荷を見ながら必要台数分すべて投入する
4. 最終的に DC Redis を撤去する

### ポート

ElastiCache は 1 クラスタ = 1 port という、Redis クラスタとしては一般的な構成です。一方移行前の DC Redis は、**1台の物理サーバー上に Redis プロセスを複数（複数 port, 6379, 6380, 6381, ...）立てるという** 特殊な構成でした。
データセンターにあるサーバーは2桁コアあるようなハイスペックのものしかなく、シングルスレッドで動作する Redis の1プロセスだけに1台のサーバーを使うとマシンスペックを余らせてしまうため、サーバー1台あたり複数の Redis プロセスを立てて使っていたようです。

もともと DC Redis の 1台あたり複数 port という構成を前提に書かれていたアプリケーション実装は、port 数が異なる DC Redis と ElastiCache が混在する状態を扱えるようにするために、かなり大きく見直す必要がありました。実装の細かい話はここではしませんが、ElastiCache に全て置き換わったら要らなくなる実装ということで、 _かなり無茶をして_ DC Redis と ElastiCache の混在状態を扱えるようにしました。

さらに、DC Redis が複数の port を使うせいで、DNS ラウンドロビン（Weighted Routing）の配下に DC Redis を直接配置することができませんでした。DNS ラウンドロビンは、名前解決の結果として host しか返すことができず、A10 のように「クライアントが接続してきた port とは異なる複数の port へルーティングする」機能を持っていません。そのため、DC Redis（1ホストあたり複数 port）への接続を DNS ラウンドロビンだけで直接行おうとすると、1ホストにつき1 port にしかルーティングできず、利用できる Redis プロセス数が本来の一部に落ち込んでしまいます[^3]。そのため、移行期間中は Route 53 の Weighted Routing の配下に A10 LB を残し、A10 が DC Redis の各プロセスへの分散を引き続き担う二段構成になっていました。

[^3]: 実際に DNS ラウンドロビンの直下に DC Redis を配置したところ、この問題が発覚してすぐに変更を取り消したことがありました。😇

### キャパシティプランニング

ElastiCache を何クラスタ用意すればよいかは、1クラスタあたりの同時接続数の推奨値から逆算して決めました。AWS サポートからは、ElastiCache は1ノードあたりの同時接続数を10000以下に抑えるのが望ましいという推奨をいただいていました。この推奨値と、移行前の DC Redis のピーク時の同時接続数の実測値から、必要な ElastiCache のクラスタ数を算出しました。

以上を踏まえると、移行の途中経過では、DC Redis と ElastiCache が Route 53 の Weighted Routing 配下で共存する、次のような構成になります。

```mermaid
flowchart LR
  Client["ユーザー端末<br>（モンストアプリ）"]

  A10App["A10 LB<br>（App 用 VIP）"]

  subgraph AppGroup["App サーバー群（複数台）"]
    direction LR
    App1[App]
    App2[App]
    App3[App]
    AppEtc[...]
  end

  R53["Route 53<br>(Weighted Routing)"]

  A10["A10 LB<br>（Redis 用 VIP）"]

  subgraph DCRedis["DC Redis（撤去中）"]
    direction TB
    subgraph DH1[DC Redis ホスト]
      direction TB
      D1["Redis プロセス"]
      D2["Redis プロセス"]
      D3[...]
    end
    subgraph DH2[DC Redis ホスト]
      direction TB
      D4["Redis プロセス"]
      D5["Redis プロセス"]
      D6[...]
    end
    subgraph DH3["DC Redis ホスト ..."]
      direction TB
      D7[...]
    end
  end

  subgraph Valkey["ElastiCache（投入中）"]
    direction TB
    V1["ElastiCache クラスタ"]
    V2["ElastiCache クラスタ"]
    V3["ElastiCache クラスタ"]
    V4["ElastiCache クラスタ"]
    V5["ElastiCache クラスタ"]
    VEtc[...]
  end

  subgraph BatchGroup["Resque worker サーバー群（複数台）"]
    direction LR
    Batch1[Resque worker]
    Batch2[Resque worker]
    Batch3[Resque worker]
    BatchEtc[...]
  end

  Client -- リクエスト --> A10App
  A10App --> AppGroup
  AppGroup -- enqueue --> R53
  R53 -- "weight = 1/2" --> A10
  A10 --> D1
  A10 --> D2
  A10 --> D3
  A10 --> D4
  A10 --> D5
  A10 --> D6
  A10 --> D7
  R53 -- "weight = 1/12" --> V1
  R53 -- "weight = 1/12" --> V2
  R53 -- "weight = 1/12" --> V3
  R53 -- "weight = 1/12" --> V4
  R53 -- "weight = 1/12" --> V5
  R53 -- "weight = 1/12" --> VEtc
  D1 -- dequeue --> BatchGroup
  D2 -- dequeue --> BatchGroup
  D3 -- dequeue --> BatchGroup
  D4 -- dequeue --> BatchGroup
  D5 -- dequeue --> BatchGroup
  D6 -- dequeue --> BatchGroup
  D7 -- dequeue --> BatchGroup
  V1 -- dequeue --> BatchGroup
  V2 -- dequeue --> BatchGroup
  V3 -- dequeue --> BatchGroup
  V4 -- dequeue --> BatchGroup
  V5 -- dequeue --> BatchGroup
  VEtc -- dequeue --> BatchGroup
```

重みは説明用の例で、実際には段階的に ElastiCache の比率を上げ、DC Redis（A10）の比率を下げる操作をしました。

## 移行前に対応した既存の問題

ElastiCache への移行とは直接は関係ないのですが、移行前にできれば解決したい Resque の問題があったので、先に解決することにしました。

### Resque の queue 待ち時間を計測できるようにする

Resque は実装がシンプルなため、Resque の queue 監視では「ジョブの enqueue から dequeue まで何秒待たされているか（queue 待ち時間）」を直接観測できていませんでした。enqueue 中のジョブの件数ベースのアラートは存在しましたが、queue ごとにジョブの消化スピードが異なることなどから適切な閾値を決めづらく、非エンジニアのメンバーとも「現在ジョブが◯秒遅延している」といった会話ができない状態でした。また、 DC Redis から ElastiCache へ移行する際に性能が大きく悪化していないことを確認するためにも、ジョブの queue 待ち時間を直接観測できるようにしておきたいと考えました。

そこで、ElastiCache へ移行する前に Resque の queue 待ち時間が観測できるように実装を改良しました。技術的には、Resque の全てのジョブに `enqueued_at` という enqueue 時刻を表すフィールドを追加し、[redis_exporter](https://github.com/oliver006/redis_exporter) が実行する Lua スクリプトで `LINDEX resque:queue:<queue> 0` により先頭ジョブを取得し、そのジョブの `enqueued_at` から経過時間を算出する方式を採用しています。[ElastiCache でも Lua スクリプトが使える](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/BestPractices.Clients.Redis.LuaScripts.html)ので、ElastiCache に移行した後も同様の監視ができます。

これを移行前に実装しておいたことで、ElastiCache への移行時にジョブの queue 待ち時間が増えていないかどうかを直接観測でき、安心して ElastiCache への移行を進めることができました。

## 移行で発生した問題

移行の際、1つ問題が発生しました。

### ジョブが偏る

ElastiCache を1台だけ投入し、全体のジョブのうち一部だけを ElastiCache に流すように Route 53 の Weighted Routing を設定しました。ところが、実際の Redis の `rpush` コマンドの実行回数を見ると、ElastiCache には設定した重みよりも大幅に多くのトラフィックが流れてしまっていました。AWS 内で閉じたテストでは正しく分散できていたため、本番特有の要因を疑って調査しました。

原因は複合的でした。

**原因1: オンプレの unbound による DNS キャッシュ**

モンストの App サーバーは現在もオンプレのサーバー上にあり、オンプレのネットワークに置かれた [unbound](https://nlnetlabs.nl/projects/unbound/about/) という DNS キャッシュサーバー経由で名前解決し、AWS Direct Connect を跨いで ElastiCache にアクセスしに来ます。

この unbound が、Route 53 の Weighted Routing の応答までキャッシュしてしまっていたことが問題でした。Weighted Routing は、問い合わせのたびに「複数の候補のうち1つ」を重み付けで選んで返す方式です。ラウンドロビンとは異なり、1回の応答には1つの宛先しか含まれないため、その応答がキャッシュされると、キャッシュされている間は常に同じ1つの宛先だけが返り続けてしまいます。

Route 53 のレコード自体は TTL=1 のように短い時間に設定していましたが、オンプレの全 App サーバーが同じ unbound を共有して参照しているため、この1秒という短い時間の中でも、App サーバーの全台再起動時などには多数の App サーバーからの問い合わせが、キャッシュされた同じ1つの宛先に集中してしまっていました。

なお、この問題は Route 53 の Weighted Routing に特有のものです。もし [RFC 1794](https://www.rfc-editor.org/info/rfc1794/) で定義されているような、1つの A レコードに複数の IP アドレスをまとめて返す従来型の DNS ラウンドロビンであれば、応答がキャッシュされても App サーバー側は毎回同じ複数の IP アドレスの中から接続先を選べるため、今回のような偏りは起きません。ElastiCache のようにドメイン名（CNAME）でエンドポイントが発行されるサービスには RFC 1794 のラウンドロビンが使えず（前述の通り）Weighted Routing を選ばざるを得なかったことが、結果的にこのキャッシュ問題を引き起こしやすい構成につながっていました。

この問題に検証段階で気づけなかったのは、検証時に使っていた staging 環境の App サーバーが EC2 上にあったためでした。EC2 の App サーバーは unbound を経由せず Route 53 で直接名前解決を行うため、この「共有キャッシュによる集中」という現象自体が再現されませんでした。

**対策1**

unbound に `stub-zone` と `stub-no-cache: yes` を設定し、Weighted Routing 関連の名前解決についてはキャッシュせず毎回 Route 53（権威サーバー）に問い合わせるよう変更しました。
これにより、Weighted Routing をしている Route 53 の素のレコードを各 App サーバーが直接取りに行くようになり、App サーバーが DC Redis/ElastiCache に接続しようとするたびに、毎回重みに従ってランダムに接続先が決定されるようになりました。

**原因2: ElastiCache の idle connection timeout 未設定**

Resque の enqueue 用のコネクションは、一度確立すると App サーバーのプロセスを再起動するまでほぼ永遠に使い回されます。DC Redis 側には接続がアイドル状態になったら切断する timeout 設定があり、定期的にコネクションが張り直されていましたが、ElastiCache のパラメータグループには同等の設定が入っておらず、一度確立されたコネクションが解放されないままになっていました。

この差が、コネクションの偏りにつながりました。DC Redis 側は idle timeout によって定期的にコネクションが切断・再接続されるため、その都度 DNS の向き先が再評価されます。一方 ElastiCache 側は一度掴んだコネクションが切断されないため、DNS の向き先が再評価される機会がほとんどありません。

状態遷移として表すと、次のようなイメージです。

```mermaid
stateDiagram-v2
    [*] --> 接続先選択中
    接続先選択中 --> DC_Redis接続中 : DNS抽選（DC Redis の重み）
    接続先選択中 --> ElastiCache接続中 : DNS抽選（ElastiCache の重み）
    DC_Redis接続中 --> 接続先選択中 : idle timeout
    ElastiCache接続中 --> ElastiCache接続中 : idle timeout がないため再接続されない
```

DC Redis 側は「DC Redis接続中」と「接続先選択中」を行き来し続け、そのたびに DNS の向き先が再抽選されます。一方 ElastiCache 側は、一度入ると二度と抜け出せない状態になっています。そのため、時間が経つほど ElastiCache 側に留まったままのコネクションだけが増え続け、全体としての接続比率が意図した重みよりも ElastiCache に偏っていきました。

**対策2**

DC Redis と ElastiCache の idle timeout 設定が異なっていたことが原因だったので、ElastiCache 側にも DC Redis と同じ idle timeout を設定しました。

---

これらの対応によって、トラフィックの比率がほぼ設定した重みどおりになり、問題は解消しました。

## まとめ

DC Redis から Amazon ElastiCache (Valkey) への移行は、停止メンテナンスなしのオンライン移行として、Route 53 の Weighted Routing による DNS ラウンドロビンを使いながら段階的に進めました。移行の過程ではジョブの偏りをはじめいくつかの問題に向き合う必要がありましたが、いずれも根本原因を切り分けた上で解決し、DC Redis の完全な退役までこぎつけました。撤去から数ヶ月が経った現在も、ElastiCache は問題なく稼働しています。
