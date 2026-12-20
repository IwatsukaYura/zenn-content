---
title: '実家の親を監視するシステムを作った'
emoji: '📱'
type: 'tech'
topics: ['android', 'kotlin', 'cloudflare', 'line', '個人開発']
published: false
---

この記事は、[3-shake Advent Calendar 2026](https://qiita.com/advent-calendar/2026/3-shake) シリーズ1の24日目の記事です。

## はじめに

こんにちは、[Yura](https://zenn.dev/iwatsukayura)です。

普段はフルスタックエンジニアとして、バックエンドをメインにインフラやフロントも軽く触りながら働いています。Web技術ばかり扱っているのですが、AIが発達した今、やろうと思えばなんでもできるので、今回初めて親のためにモバイルアプリを作成しました。

今回、実家の親が**生きているかどうか**を監視するシステムを作ったので、そのアーキテクチャや使用技術について書いていこうと思います。

## 作成した背景

私は親元を離れて関東で一人暮らしをしています。

私の家庭は片親で、母親は地元で一人暮らしをしています。兄弟は母と同じ県にはいるのですが、一緒に住んでいないため母親の身に何かあった時に、誰も気づけないよな。。。とずっと心配に感じていました。

そこで、母親が生きているかどうかを自動で検知するシステムを作成しようと思い立ちました。

## 実現方法

今回システムを作る上でいくつかアイデアはありました。

- Wi-Fiのトラフィック監視
- Raspberry Pi＋人感センサー
- カメラ

といった方法は思いついたのですが、コストやプライバシーの問題から上記は採用しませんでした。

今回採用したのは、**スマホのロック解除検知**です。

一定時間以上スマホのロックが解除されていないことを検知すると、LINEに通知が飛んでくる仕組みを作成しました。

## システム全体像

### 全体アーキテクチャ

![全体アーキテクチャ](/images/parent-monitoring-android-cloudflare/architecture.jpg)

全体は大きく3つのコンポーネントで構成されています。

| **役割** | **使用技術** | **処理内容** |
| --- | --- | --- |
| データ収集 | Android / Kotlin | 母親のスマホのロック解除を検知する |
| データ保存・異常判定 | Cloudflare Workers / D1 | 最後のロック解除からの経過時間を確認する |
| 家族への通知 | LINE Messaging API | 異常や定期レポートを家族に送信する |

### 使用技術

今回の技術スタックをまとめると以下のようになります。

| **分類** | **技術** | **用途** |
| --- | --- | --- |
| Android | Kotlin | スマホアプリの開発 |
| バックエンド | JavaScript | API・異常判定ロジック |
| サーバーレス | Cloudflare Workers | バックエンドの実行環境 |
| データベース | Cloudflare D1 | SQLite互換のデータベース |
| スケジューラー | Cron Triggers | 15分ごとの定期実行 |
| 通知 | LINE Messaging API | LINEグループへの通知 |
| IaC | Terraform | インフラ構成のコード管理 |
| CI/CD | GitHub Actions | 自動テスト・自動デプロイ |

## システムアーキテクチャ

### Androidアプリの仕組み

#### ロック解除の監視について

Androidには標準でたくさんのAPIが提供されています（今回初めて知った。。。）
そこで今回は、`UsageStatsManager` というAPIを使用しています。

https://developer.android.com/reference/android/app/usage/UsageStatsManager

この中にある `KEYGUARD_HIDDEN`（ロック画面が非表示になったイベント）を取得し、最新の時刻をCloudflare D1へ記録しています。

```kotlin
val events = usageStatsManager.queryEvents(startTime, now)

while (events.hasNextEvent()) {
    events.getNextEvent(event)

    if (event.eventType == UsageEvents.Event.KEYGUARD_HIDDEN) {
        lastUnlockTime = event.timeStamp
    }
}
```

※簡略化したコードを掲載しているため、実際のコードとは異なります。

#### バックグラウンドでの動作について

実装は、**30分ごとにAndroidが記録しているロック解除イベントを取得し、最新の状態をサーバーに送信するポーリング方式をとっています。**

ロック解除イベント自体はAndroid OSが記録してくれています。

```mermaid
sequenceDiagram
    participant U as 母親
    participant A as Android OS
    participant W as WorkManager
    participant C as Cloudflare

    U->>A: 8時05分 ロック解除
    A->>A: イベントを記録
    U->>A: 8時20分 ロック解除
    A->>A: イベントを記録

    W->>W: 8時30分 定期処理起動
    W->>A: イベント履歴を取得
    A-->>W: 最新の解除は8時20分
    W->>C: 8時20分の解除情報を送信

    W->>W: 9時00分 定期処理起動
    W->>A: イベント履歴を取得
    A-->>W: 最新の解除は8時20分
    W->>C: 8時20分の解除情報を送信
```

30分ごとに行っている処理は以下のとおりです。

1. 使用状況へのアクセス権限を確認する
2. Android OSから最大過去48時間のイベント履歴を取得する
3. `KEYGUARD_HIDDEN` イベントを抽出する
4. 最新のロック解除時刻を取得・保存する
5. バッテリー残量を取得する
6. Cloudflare WorkersにAPIリクエストを送信する

### バックエンドの仕組み

#### Cloudflare Workers

今回のバックエンドはCloudflare Workersで構築をしており、サーバーレスでの実装を行っています。（AWSで例えるとLambdaのような感じ）

https://www.cloudflare.com/products/workers/

1つのWorkerに以下の2つの処理を実装しています。

| **処理** | **実行タイミング** | **役割** |
| --- | --- | --- |
| `fetch()` | HTTPリクエスト受信時 | スマホからの報告を保存 |
| `scheduled()` | 15分ごと | 異常判定・LINE通知 |

スマホ側で異常判定などをしていないため、スマホの電源が切れていたとしてもクラウド環境での定期実行により、家族への通知を可能にしています。

#### 異常検知ロジック

今回このシステムでは2種類の経過時間を管理するようにしています。

```js
const idle = now - (row.activity ?? row.started);
const offline = now - row.received;
```

- `idle` は最後のロック解除からの経過時間
- `offline` は最後の通信からの経過時間

なぜ2つにしているか、少し具体例で考えてみましょう。

| **最終ロック解除** | **最終通信** | **考えられる状況** |
| --- | --- | --- |
| 1時間前 | 10分前 | 通常の利用状態 |
| 13時間前 | 10分前 | 通信は正常だが、新しい解除がない |
| 13時間前 | 13時間前 | 電池切れ・通信障害・アプリ停止など |
| 20時間前 | 10分前 | 長時間ロック解除が検知されていない |

通信自体は正常でも、母親がスマホを操作しているとは限りません。
逆に、通信が停止していても、母親が普通にスマホを使っていることがあります。
この違いを判別するために2つの時刻を管理しています。

現在の判定ロジックは以下のとおりです。

```mermaid
flowchart TD
    A[15分ごとに実行] --> B{解除から20時間以上？}
    B -->|Yes| C[現地確認を依頼]
    B -->|No| D{16時間以上？}
    D -->|Yes| E[再度の電話確認]
    D -->|No| F{12時間超？}
    F -->|Yes| G[電話確認を依頼]
    F -->|No| H{以前に異常を通知した？}
    H -->|No| I[通知なし]
    H -->|Yes| J{通信・読み取りも回復？}
    J -->|Yes| K[復旧通知]
    J -->|No| I
    C --> L{前回と同じ段階？}
    E --> L
    G --> L
    L -->|Yes| I
    L -->|No| M[LINE通知]
```

### LINE通知の仕組み

LINE公式アカウントを作成し、Messaging APIを使用しています。

```mermaid
sequenceDiagram
    participant C as Cron Triggers
    participant W as Workers
    participant D as D1
    participant L as LINE Messaging API
    participant F as 家族グループ

    C->>W: 15分ごとに起動
    W->>D: 最新状態を取得
    D-->>W: ロック解除・通信・通知状態
    W->>W: 異常判定

    alt 通知が必要
        W->>L: Push Message
        L-->>W: 受付成功
        W->>D: 通知済み状態を更新
        L->>F: LINEメッセージ配信
    end
```

異常検知時のアラートだけでなく、異常がない日も毎日20時に定期レポートを送信し、システム自体が正常に稼働していることも確認できるようにしています。

また、LINE APIの通信エラーが起きた場合の重複送信を防ぐため、`X-Line-Retry-Key` という仕組みも使用しています。

参考：[LINE Developers – APIリクエストの再試行](https://developers.line.biz/ja/docs/messaging-api/retrying-api-request/)

### おまけ：インフラ / CI/CD

インフラもコードで管理しています。

```mermaid
flowchart TD
    A[開発用Mac] -->|Git Push| B[GitHub Private Repository]
    B --> C[GitHub Actions]

    C --> D[Android Build / Test / Lint]
    C --> E[Worker Test]
    C --> F[Terraform Validate]

    D --> G{全テスト成功}
    E --> G
    F --> G

    G -->|main| H[Wrangler Deploy]
    H --> I[Cloudflare Workers]

    A -->|Terraform Apply| J[Cloudflare Infrastructure]
    J --> K[D1 Database]
    J --> L[Cron Triggers]
    J --> I
```

**Terraform**

以下のインフラリソースを管理しています。

- Cloudflare Workers
- Cloudflare D1
- Cloudflare Workers Cron Trigger
- workers.devの公開設定

tfstateは現在、開発用Macでローカル管理しています。

**GitHub Actions**

GitHubにPushすると、自動で以下の検証が走ります。

| **項目** | **使用技術** |
| --- | --- |
| Android単体テスト | JUnit |
| Androidビルド | Gradle |
| Android静的解析 | Android Lint |
| Worker単体・結合テスト | Node.js / Miniflare |
| インフラ構成検証 | Terraform |
| デプロイ | Wrangler |
| デプロイ後の疎通・認証確認 | HTTPリクエスト |

## 運用後の問題

システム構築後に1、2日間テスト運用を行っていたところ、母親は正常にスマホを使用しているにもかかわらず、12時間の異常検知のLINEが届いてしまいました。

調査の結果、Androidにはアプリの利用頻度によってバックグラウンド処理を制限する [`App Standby Buckets`](https://developer.android.com/topic/performance/appstandby?hl=ja) という仕組みがあるようで、これによって処理がストップしていました。

https://developer.android.com/topic/performance/appstandby?hl=ja

本人の了承を取り、今回作成したアプリをバッテリー最適化の対象から除外することで解決しました。

## おわりに

今回久しぶりに個人開発（？）をしましたが、必要なものをAIと壁打ちしながらすぐ作れるのは、ほんとに良い時代になったなと感じました。

今回はコスト面やスモールスタートを意識して上記のような構成にしましたが、仕組み上、数時間経過してからでないと検知できないという課題もあります。今後は即時検知できる仕組みや、Raspberry Pi＋人感センサーを使った構成にもチャレンジしたいなと思っています。

作っておいてなんですが、このシステムから異常検知が届かないことを願っています（笑）
