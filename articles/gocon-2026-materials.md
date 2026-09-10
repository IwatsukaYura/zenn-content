---
title: 'Go Conference 2026 登壇資料・関連記事まとめ'
emoji: '🐿️'
type: 'tech'
topics: ['go', 'golang', 'gocon', 'イベントレポート']
published: false
---

## はじめに

2026年9月11日（金）に、東京・中野セントラルパークサウスで [Go Conference 2026](https://gocon.jp/2026/) が開催されます。

カンファレンスの当日は複数トラックが並行して走るため、どうしても「見たかったのに裏番組だった」セッションが出てきます。私自身、毎回あとから資料を探し回ることになるので、今年は**セッションごとの登壇資料と関連記事を1ページに集約する**ことにしました。

本記事は、開催前の時点で公開されている情報（タイムテーブル、スポンサー各社の登壇告知、登壇テーマに関連する既公開記事）を先にまとめたものです。当日以降、登壇者の方が SNS やスライド共有サービスで資料を公開され次第、随時追記していきます。

:::message
本記事は開催前に作成しているため、タイムテーブルは変更される可能性があります。最新の情報は必ず[公式タイムテーブル](https://gocon.jp/2026/timetable/)をご確認ください。
また、資料リンクの追加・修正の提案は歓迎です。コメント欄などでお知らせいただけると助かります。
:::

## 開催概要

| 項目 | 内容 |
| --- | --- |
| イベント名 | Go Conference 2026 |
| テーマ | Go Far, Go Together |
| 開催日 | 2026年9月11日（金） |
| 会場 | 中野セントラルパークサウス（東京都中野区） |
| 形式 | オフライン + オンライン配信のハイブリッド |
| 主催 | Gophers Japan |
| 公式サイト | https://gocon.jp/2026/ |
| connpass | https://gocon.connpass.com/event/397800/ |
| 公式X | [@goconjp](https://x.com/goconjp) |
| アーカイブ | [Gophers Japan (YouTube)](https://www.youtube.com/@GoConference) |

オンライン視聴は無料枠が用意されています。チケットの詳細は gihyo.jp の記事 [9/11開催「Go Conference 2026」、7/8から第1弾チケット販売開始](https://gihyo.jp/article/2026/07/gocon-2026-ticket) が分かりやすいです。

## セッション別 資料まとめ

セッションごとに「登壇資料」と「関連記事」を並べています。
**「登壇資料」が未記載のものは、本記事執筆時点で公開を確認できていないもの**です。公開を確認でき次第、追記します。

### Keynote: Open Source, Open World

- 登壇者: sanposhiho さん
- 時間: 10:30 - 11:10（40分）

Kubernetes のメンテナとしても活動されている sanposhiho さんによる基調講演です。OSS へのコントリビューションとコミュニティをテーマにしたセッションになりそうです。

- 登壇資料: （公開され次第追記）

### 海上で動くGoサーバー: goroutineとchannelでさばく航行データストリーム

- 登壇者: Atsuki Seo さん
- 時間: 11:25 - 12:05（40分）

船舶の航行データという、遅延も欠損も前提にせざるを得ないストリームを goroutine と channel でどう捌くか、という実践寄りのセッションです。

- 登壇資料: （公開され次第追記）

### When Goroutines Are Not Enough: Runtime Locality in High-Throughput Go

- 登壇者: Takeru Hayasaka さん
- 時間: 11:25 - 12:05（40分）

goroutine を並べるだけでは性能が頭打ちになる領域の話です。Go ランタイムのスケジューリングと、CPU・メモリのローカリティに踏み込む内容が期待されます。

- 登壇資料: （公開され次第追記）

### Goにおけるコンソールゲーム開発最前線 〜非対応環境でランタイムを動かす技術〜

- 登壇者: Hajime Hoshi さん
- 時間: 14:00 - 14:20（20分）

2Dゲームライブラリ [Ebitengine](https://ebitengine.org/) の作者による、Go 公式が対応していないコンソール環境でランタイムを動かすという内容です。

- 登壇資料: （公開され次第追記）

### Goと一緒に育つCLI — 9年のOSS保守で見た標準ライブラリとtestingの進化

- 登壇者: Tatsuya Kaneko さん
- 時間: 14:35 - 14:55（20分）

9年間 OSS の CLI を保守してきた視点から、標準ライブラリと `testing` パッケージの変遷を振り返るセッションです。

- 登壇資料: （公開され次第追記）

### synctest時代のhttptest: Go 1.27で変わるHTTPサーバテストの裏側

- 登壇者: budougumi0617 さん
- 時間: 15:05 - 15:25（20分）

Go 1.27 で `net/http/httptest` に追加された `NewTestServer()` がテーマです。従来の `httptest.NewServer` が localhost の空きポートで実際に TCP 通信していたのに対し、`NewTestServer()` はインメモリで HTTP 通信を完結させるため、`testing/synctest` との相性が良いという話になりそうです。

- 登壇資料: （公開され次第追記）
- 関連記事:
  - [Go 1.27のhttptest.NewTestServerをAPIクライアントのテストで使ってみて分かったこと](https://zenn.dev/catatsuy/articles/8e8dbf6afd1196)（catatsuy さん）
  - [net/http/httptest: synctest support · Issue #76608 · golang/go](https://github.com/golang/go/issues/76608)（本家の提案 Issue）
  - [Goのtestを理解する - httptestサブパッケージ編](https://budougumi0617.github.io/2020/05/29/go-testing-httptest/)（登壇者ご本人による過去記事）

### 標準パッケージに uuid が追加された背景から見る Go らしい意思決定

- 登壇者: convto さん
- 時間: 15:40 - 16:00（20分）

Go 1.27 で `uuid` が標準ライブラリ入りするまでの議論を追いながら、Go というプロジェクトの意思決定の仕方を読み解くセッションです。2018年の最初の提案が凍結された経緯や、`github.com/google/uuid` の利用実態（v4 が約94%）を踏まえて v4 と v7 の両方を採用した判断など、proposal を追っていると面白い題材だと思います。

- 登壇資料: （公開され次第追記）
- 関連記事:
  - [Go 1.27 から uuid 実装がサポートされる！ので個人的に気になった議論とその着地をまとめてみた](https://zenn.dev/layerx/articles/f7124d4e761c1f)
  - [UUIDがGoの標準ライブラリになるまで](https://zenn.dev/tokium_dev/articles/2026-05-01-go-uuid)
  - [Go 1.27 リリース連載： uuid | フューチャー技術ブログ](https://future-architect.github.io/articles/20260804a/)

### TinyGo 開発サイクルを高速化する：Go で作るエミュレータ入門

- 登壇者: Hiroki Kurasawa さん
- 時間: 15:40 - 16:00（20分）

TinyGo での組み込み開発において、実機への書き込み待ちがボトルネックになる問題に対して、Go でエミュレータを書いて開発サイクルを回すという内容です。

- 登壇資料: （公開され次第追記）

### スポンサーセッション

| 時間 | 企業 | タイトル | 登壇者 |
| --- | --- | --- | --- |
| 12:20 - 12:35 | 株式会社ミラティブ | 動画配信サーバーにおけるGC負荷低減の取り組み | 八谷航太 さん |
| 12:45 - 13:00 | エムスリー株式会社 | （タイトル未確認） | - |

このほか、エウレカなどのスポンサーセッションも予定されています。

## スポンサー各社の登壇告知エントリ

登壇の背景や、どのメンバーがどのセッションに登壇するかが書かれているエントリです。セッションを選ぶ前に読んでおくと解像度が上がります。

- [Go Conference 2026 にGoルドスポンサーとして協賛し、LayerXメンバーが登壇します #gocon - LayerX エンジニアブログ](https://tech.layerx.co.jp/entry/2026/09/07/120044)
- [Go Conference 2026 に Silver スポンサーとして今年も協賛いたします - every Tech Blog](https://tech.every.tv/entry/2026/09/07/151229)
- [Go Conference 2026のまとめ - Findy Conference](https://conference.findy-code.io/events/gocon-2026/244)

## 予習に使える関連資料

セッションのテーマに直接ひもづくものではありませんが、当日の理解を助けてくれる記事・資料です。

- [静的解析からみるGoの過去と未来](https://zenn.dev/knowledgework/articles/1e176605a3c6e3)
- [Go 1.27リリース連載：インデックス+HTTP/3(定期観察)+SIMD(第2弾) | フューチャー技術ブログ](https://future-architect.github.io/articles/20260728a/)
- [Go Conference mini in Sendai 2026 : Goに新機能を提案し実装されるまでのフロー徹底解説 - Speaker Deck](https://speakerdeck.com/yamatoya/go-conference-mini-in-sendai-2026-gonixin-ji-neng-woti-an-sishi-zhuang-sarerumadenohuroche-di-jie-shuo)
- [Go Conference mini in Sendai 2026 登壇&参加レポート - ZOZO TECH BLOG](https://techblog.zozo.com/entry/go-con-mini-in-sendai-2026)

## 資料を探すときのコツ

登壇資料は公式サイトに集約されるとは限らず、登壇者ご本人が X や Speaker Deck / ドクセルで個別に公開されるケースが多いです。私は毎回このあたりを見に行っています。

- X で `#gocon` ハッシュタグを検索する（当日〜翌日がピーク）
- [Speaker Deck](https://speakerdeck.com/) で「Go Conference 2026」を検索する
- [ドクセル](https://www.docswell.com/) で同様に検索する
- 登壇者の所属企業のテックブログを見る（登壇レポートに資料が貼られることが多い）
- [Gophers Japan の YouTube チャンネル](https://www.youtube.com/@GoConference) でアーカイブ動画を待つ

コマンドラインから探す場合は、公開されている `sitemap.xml` を舐めるより、素直に検索したほうが早いです。とはいえ、集めたリンクを手元で管理するくらいなら Go で書いてしまうのも一興です。

```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
)

// Talk はセッション1件分の資料リンクを表します。
type Talk struct {
	Title    string `json:"title"`
	Speaker  string `json:"speaker"`
	SlideURL string `json:"slide_url,omitempty"`
}

func main() {
	talks := []Talk{
		{Title: "Open Source, Open World", Speaker: "sanposhiho"},
		{
			Title:    "synctest時代のhttptest",
			Speaker:  "budougumi0617",
			SlideURL: "", // 公開され次第埋める
		},
	}

	// 資料が未公開のセッションだけを洗い出す
	var pending []Talk
	for _, t := range talks {
		if t.SlideURL == "" {
			pending = append(pending, t)
		}
	}
	fmt.Fprintf(os.Stderr, "未取得: %d件\n", len(pending))

	enc := json.NewEncoder(os.Stdout)
	enc.SetIndent("", "  ")
	if err := enc.Encode(talks); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

## まとめ

開催前時点での Go Conference 2026 の資料・関連記事をまとめました。

現時点では登壇スライドそのものはほとんど公開されていませんが、Go 1.27 の `uuid` や `httptest.NewTestServer` のように、**セッションのテーマがすでに世の中の記事で議論されているもの**はいくつもあります。事前に関連記事を読んでおくと、当日のセッションで得られるものがだいぶ変わってくるはずです。

当日以降、公開された登壇資料を随時この記事に追記していきます。「この資料が抜けている」「リンクが違う」などありましたら、ぜひ教えてください。

それでは、当日会場でお会いしましょう。Go Far, Go Together 🐿️
