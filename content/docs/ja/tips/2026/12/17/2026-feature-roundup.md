---
title: 2026年のLINE Developersプロダクトの新機能を振り返る
navigation: true
description: こんにちは！テクニカルライターの古木です。
meta: >-
  {"date":"2026-12-17 00:00 UTC","tags":"line-mini-app, liff,
  messaging-api","locale":"ja","sidebar":false}
path: /ja/tips/2026/12/17/2026-feature-roundup
__hash__: TkuFrUZScLvJ9KPWgd19ctwjht_picvX9aCkQsDiYcI
seo:
  title: 2026年のLINE Developersプロダクトの新機能を振り返る
  description: こんにちは！テクニカルライターの古木です。
---

::Tips
# :page-title

  :::display-date{date="2026/12/17" .!mb-20}

  :::

こんにちは！テクニカルライターの古木です。

2026年も残りわずかですね。そこで今回は、今年LINE Developersサイトで公開したアップデートの中から、私個人が特に注目した3つの新機能を紹介します。

  :::toc

  :::

## 1. アプリ内課金機能でデジタルコンテンツの販売が可能に（LINEミニアプリ）

2月に、日本のLINEミニアプリ向けに[アプリ内課金機能が正式にリリース](/news/2026/02/19/line-mini-apps-in-app-purchase/)されました。

必要な手続きを済ませると、アプリ内課金機能を使って、認証済ミニアプリ内で消耗型のデジタルコンテンツを販売できます。ユーザーにとって馴染みのあるApp StoreやGoogle Playで決済できるため、手軽に購入できる点も魅力です。

**関連リンク**：

- [アプリ内課金の概要](/docs/line-mini-app/in-app-purchase/overview/)
- [アプリ内課金 開発ガイドライン](/docs/line-mini-app/in-app-purchase/iap-guidelines/)

## 2. `liff.requestFriendship()`メソッドでシームレスに友だち追加が可能に（LIFF、LINEミニアプリ）

3月に[LIFF v2.28.0で追加された`liff.requestFriendship()`メソッド](/news/2026/03/24/release-liff-2-28-0/)を使うと、アプリの利用を中断することなく、LINE公式アカウントの友だち追加やブロック解除を促すことができます。会計や手続きの完了後にLINE公式アカウントからのクーポン配布を案内するなど、ユーザーが友だち追加のメリットを感じやすいタイミングで使うと効果的です。

さらに、[LIFF v2.30.0で追加された`template`プロパティ](/news/2026/08/17/release-liff-2-30-0/)を使うと、ダイアログに表示する案内メッセージを変更できます。「クーポン」や「重要なお知らせ」など15種類のテンプレートが用意されており、友だち追加のメリットをより具体的に伝えることができます。

  :::admonition{title="LIFF SDKの旧バージョンの利用制限" type="note"}
  LIFF SDK v2.20.0からv2.31.0までのバージョンには、[利用制限が適用されています](/news/2026/11/24/liff-sdk-issue/)。LIFF SDK v2.31.1以降を使用してください。
  :::

**関連リンク**：

- [`liff.requestFriendship()`メソッドならLINE公式アカウントの友だち追加やブロック解除を自然に促すことができます](/tips/2026/05/21/line-request-friendship/)
- [友だち追加のメリットを`liff.requestFriendship()`の`template`プロパティで伝えよう](/tips/2026/09/03/liff-request-friendship/)
- [liff.requestFriendship()](/reference/liff/#request-friendship)

## 3. リッチメニューの統計情報が取得可能に（Messaging API）

7月には、Messaging APIで作成した[リッチメニューの統計情報を取得](/news/2026/07/01/rich-menu-insight/)できるようになりました。表示回数や領域ごとのクリック数を把握できるため、メニューの配置や文言を変更した前後の効果測定など、運用改善に活かすことができます。

**関連リンク**：

- [リッチメニューの統計情報（合計）を取得する](/reference/messaging-api/#get-rich-menu-insight-summary)
- [リッチメニューの統計情報（日別）を取得する](/reference/messaging-api/#get-rich-menu-insight-daily)

## おわりに

今回は、2026年のニュースから、私が特に注目した3つの新機能を紹介しました。気になる機能があれば、ぜひご自身のサービスへの導入を検討してみてください。

今年の新機能に関するニュースは、[付録の一覧](#feature-news-list)にまとめています。年末の振り返りに、ぜひチェックしてみてください！

**この記事の著者**

ふるき（テクニカルライター）：[LINE Developersサイト](/)のドキュメントを担当。テクニカルライティングに関するコミュニティ「[Technical Writing Meetup](https://tw-meetup.connpass.com/){rel="[\"nofollow\"]"}」を主催。

## 付録：2026年の新機能ニュース一覧

2026年12月16日までにLINE Developersサイトで公開したニュースから、新機能のリリースや機能拡張、ツール改善などに関する主な記事を掲載日順にまとめました。

| 日付          | プロダクト                     | ニュースタイトル                                                                                                            |
| ----------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 2026年1月8日   | LINEミニアプリ                 | [日本の新規LINEミニアプリチャネルにおいて、2026年1月8日より「チャネル同意の簡略化」機能が常に有効になりました](/news/2026/01/08/channel-consent-simplification/)     |
| 2026年1月21日  | Messaging API、LINE公式アカウント | [Messaging APIにおいて、計測タグを使用したウェブトラフィックオーディエンスを利用できるようになりました](/news/2026/01/21/tracking-tag/)                         |
| 2026年2月12日  | LIFF、LINEミニアプリ            | [2026年3月9日よりAndroid版LINEにおいてEdge-to-edgeが適用されます](/news/2026/02/12/edge-to-edge-support/)                            |
| 2026年2月12日  | LINE Developersサイト        | [LINE Developersサイトに「Tips for Developers」を新設しました](/news/2026/02/12/tips-for-developers-launch/)                     |
| 2026年2月19日  | LINEミニアプリ                 | [日本のLINEミニアプリにおいて、アプリ内課金機能を正式にリリースしました](/news/2026/02/19/line-mini-apps-in-app-purchase/)                           |
| 2026年3月11日  | LINEミニアプリ                 | [2026年3月11日より、台湾およびタイでどなたでもLINEミニアプリを公開できるようになりました](/news/2026/03/11/line-mini-app/)                                |
| 2026年3月24日  | LIFF、LINEミニアプリ            | [【更新】LIFF v2.28.0をリリースしました](/news/2026/03/24/release-liff-2-28-0/)                                                  |
| 2026年4月8日   | LINE Developersサイト        | [LINE DevelopersサイトのドキュメントのMarkdownファイルをGitHubで公開しました](/news/2026/04/08/line-developers-docs-source/)               |
| 2026年5月19日  | LIFF、LINEミニアプリ            | [LINEバージョン26.7.0から、LIFFブラウザのヘッダーの仕様が変更されました](/news/2026/05/19/liff-browser/)                                        |
| 2026年6月10日  | LINEミニアプリ                 | [日本の認証済ミニアプリにおいて、LINEミニアプリチャネルをビジネスマネージャーの組織と接続できるようになりました](/news/2026/06/10/business-manager-link/)                |
| 2026年6月24日  | LINE Developersコンソール      | [LINE Developersコンソールで開発者アカウントを削除できるようになりました](/news/2026/06/24/delete-developer-account/)                           |
| 2026年7月1日   | Messaging API             | [Messaging APIで作成したリッチメニューの統計情報が取得できるようになりました](/news/2026/07/01/rich-menu-insight/)                                 |
| 2026年8月12日  | Messaging API             | [LINE公式アカウントを含むグループトークでユーザーがメッセージを編集できるようになりました](/news/2026/08/12/messaging-api-edit-event/)                        |
| 2026年8月17日  | LIFF、LINEミニアプリ            | [【更新】LIFF v2.30.0をリリースしました](/news/2026/08/17/release-liff-2-30-0/)                                                  |
| 2026年8月26日  | LINEミニアプリ                 | [「チャネル同意の簡略化」機能が有効なLINEミニアプリをよりスムーズに開くことができるようになりました](/news/2026/08/26/line-mini-app-launch-flow/)                  |
| 2026年9月2日   | LINEミニアプリ                 | [【更新】LINEミニアプリの友だち追加オプションで複数のLINE公式アカウントを使用できるようになりました](/news/2026/09/02/add-friend-option/)                        |
| 2026年9月10日  | LINEミニアプリ                 | [2026年9月10日より、LINEミニアプリの説明文をAIで作成します](/news/2026/09/10/line-mini-app-description/)                                  |
| 2026年10月1日  | LINEミニアプリ                 | [LINEミニアプリのアプリ内課金で、App Store決済の手数料が減額されるプログラムへの申し込みができるようになりました](/news/2026/10/01/apple-mini-apps-partner-program/) |
| 2026年10月27日 | Messaging API             | [Messaging APIにおいて、URIアクションで指定可能なURIの最大文字数を10,000に引き上げました](/news/2026/10/27/uri-action/)                            |
| 2026年11月9日  | LINEミニアプリ                 | [LINEミニアプリの友だち追加オプションにおいて、「チャネル同意画面に表示するLINE公式アカウントを切り替える」機能の提供を再開しました](/news/2026/11/09/add-friend-option/)        |
| 2026年11月10日 | LINEミニアプリ                 | [日本のユーザー向けに、認証済ミニアプリの検索結果の表示内容を変更します](/news/2026/11/10/mini-app-search/)                                            |
| 2026年11月25日 | Flex Message Simulator    | [Flex Message Simulatorをリニューアルしました](/news/2026/11/25/flex-message-simulator-redesign/)                              |
| 2026年12月3日  | Messaging API             | [Messaging APIで獲得日からの利用日数を指定してクーポンを作成できるようになりました](/news/2026/12/03/coupon-validity-period/)                         |

  :::tags
  ---
  tags: line-mini-app, liff, messaging-api
  lang: en
  section: tips
  ---
  :::
::
