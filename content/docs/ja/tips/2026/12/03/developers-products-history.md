---
title: Messaging APIの変遷から振り返るLINE Developersプロダクトのこれまで
navigation: true
description: こんにちは！昔語り大好きおじさんです。
meta: >-
  {"date":"2026-12-03 00:00
  UTC","tags":"messaging-api","locale":"ja","sidebar":false}
path: /ja/tips/2026/12/03/developers-products-history
__hash__: UP_8Jnt7sCBZD8-Y8xOZCcb0x32KaEqZ6TZXxgLZXR0
seo:
  title: Messaging APIの変遷から振り返るLINE Developersプロダクトのこれまで
  description: こんにちは！昔語り大好きおじさんです。
---

::Tips
# :page-title

  :::display-date{date="2026/12/03" .!mb-20}

  :::

こんにちは！昔語り大好きおじさんです。

今回は、いつもの開発Tipsから少し趣向を変えて、Messaging APIが今の形になるまでを振り返ります。APIのインタフェースを入り口に、SDKやドキュメントなど開発を支えるLINE Developersプロダクトがどのように変わってきたかを紹介します。

## はじまりは、限られたパートナー向けのコンソール

LINE Developersコンソールは2013年にはすでに存在していました。ただし、当時利用できたのはLINEと契約を結んだ一部のパートナー企業だけでした。

![緑色のヘッダーを採用していた当時のLINE Developersコンソール](/media/tips/2026/history-origin.png)

これが当時のLINE Developersコンソールです。今のコンソールとは、ずいぶん雰囲気が違いますね。

転機となったのは2016年3月24日に開催された「LINE CONFERENCE TOKYO 2016」です。このカンファレンスで、LINEのビジネスプラットフォーム化に向けた「ユーザーと企業を繋ぐオープン化戦略」を発表しました。

そして同年4月7日、現在のMessaging APIの前身となる「BOT API Trial Account」を1万名の開発者向けに提供開始しました。より多くの開発者がLINE上で動作するボットを作成できるようになったのです。

## Messaging APIの前身、BOT API Trial

まずは当時のAPIでスタンプを送信するリクエストを見てみましょう。

```http
POST /v1/events HTTP/1.1
Content-Type: application/json; charset=UTF-8
X-LINE-ChannelToken: {Channel Access Token}

{
  "to": ["{User ID}"],
  "toChannel": 1383378250,
  "eventType": "138311608800106203",
  "content": {
    "contentType": 8,
    "toType": 1,
    "contentMetadata": {
      "STKVER": "100",
      "STKPKGID": "446",
      "STKID": "1988"
    }
  }
}
```

この例では `toChannel` と `eventType` に謎の固定値（マジックナンバー）を使っています。メッセージの種類を指定している `contentType: 8` もマジックナンバーですね。また、スタンプの情報は `STKPKGID` や `STKID` といったパッと見、意味がわかりづらいフィールドで指定していました。

この形になっていたのは、当時のBOT APIが既存の「チャネル間のイベント配送」のしくみを利用していたためです。

![](/media/tips/2026/history-diagram-trialbot.png)

（図はメッセージ配信のしくみを説明するための概念図です。実際の当時の内部構成を厳密に表したものではありません。）

開発者のサーバーからメッセージ送信用のチャネルへイベントを送ると、その内容がLINEのメッセージとしてユーザーに届きます。逆に、ユーザーから届いたメッセージは、メッセージ受信用のチャネルを通じて開発者のサーバーに通知されます。

（そう、みなさんがいつも利用する「チャネル」と同じ「チャネル」です）

つまり、開発者が行いたい「メッセージを送る」という操作を、内部では「特定のチャネルに、特定の種類のイベントを送る」という処理で実現していました。`toChannel` や `eventType` は、そのための指定だったのです。

既存のしくみを活かしてAPIを提供できた一方で、開発者も内部のしくみに由来する値を扱う必要がありました。APIを使うために覚えることが多く、使いやすさには改善の余地がありました。

こうしたAPIを使いやすくするため、同年4月15日には「Trial Bot SDK」も提供しました。SDKがリクエストの組み立てを担うことで、開発者がこうした詳細を直接扱う手間を減らしました。

## わずか半年で現在につながる新しいMessaging APIへ

BOT API Trial Accountの提供開始から約半年後の2016年9月29日、[Messaging APIをリリースしました](/news/2016/09/29/msg-api-updated/)。このとき、使いやすくなるようAPIのインタフェースを大きく見直しました。

現在、スタンプを[プッシュメッセージ](/reference/messaging-api/#send-push-message)として送るリクエストは次のように記述できます。

```http
POST /v2/bot/message/push HTTP/1.1
Content-Type: application/json
Authorization: Bearer {Channel Access Token}

{
  "to": "{User ID}",
  "messages": [
    {
      "type": "sticker",
      "packageId": "446",
      "stickerId": "1988"
    }
  ]
}
```

`type` に `sticker` を指定し、送りたいスタンプの `packageId` と `stickerId` を渡す。先ほどの例と比べると、何をするリクエストなのか読み取りやすくなったのではないでしょうか。

主な変更点を整理すると次のようになります。

| 項目          | BOT API Trial                      | 現在につながるMessaging APIの形式               |
| ----------- | ---------------------------------- | ------------------------------------- |
| 操作の指定       | `/v1/events` に対し、`eventType` などで指定 | `/v2/bot/message/push` など、操作に応じたパスで指定 |
| 認証          | 独自の `X-LINE-ChannelToken` ヘッダー     | 標準的な `Authorization: Bearer …` ヘッダー   |
| 内部の配送先の指定   | 固定値の `toChannel` が必要               | `toChannel` の指定は不要                    |
| メッセージの種類    | `contentType: 8` のような数値            | `type: "sticker"` のような文字列             |
| スタンプのフィールド名 | `STKPKGID`、`STKID`                 | `packageId`、`stickerId`               |

この変更を支えたのが、新しいAPIの形式と既存のチャネルイベント配信システムの形式をつなぐ変換コンポーネントです。

![](/media/tips/2026/history-diagram-messaging-api.png)

（図はメッセージ配信のしくみを説明するための概念図です。実際の当時の内部構成を厳密に表したものではありません。）

開発者から受け取ったリクエストを変換レイヤで内部のイベント形式に変換し、既存の配信システムに渡すようにしました。これにより、内部の配送先やイベント種別を開発者が意識せずに、シンプルで明快な方法でメッセージを送信できるようになりました。

なお、図はMessaging APIの提供開始当時の構成です。現在は、このチャネルイベント配信システムを利用せず、より効率的にメッセージを処理するしくみになっています。APIのインタフェースを保ちながら内部の実装も変わってきました。

## SDKとドキュメントもAPIとともに進化

Messaging APIのリリースに合わせて、APIリファレンスのデザインや構成を刷新し、概要や開発を始めるためのドキュメントも整備しました。また、新しいAPIに対応するSDKもリリースしました。APIの体系が変わったため、SDKのインタフェースも変更しています。

API自体がシンプルになったことで、SDKを使わずともHTTPクライアントを使って直接リクエストを書きやすくなりました。一方でSDKにはリクエストの組み立て以外にも役割があります。その一つがWebhookの署名検証です。

ボットサーバーに届くWebhookは、LINEプラットフォームから送信されたものか、途中で改ざんされていないかを確認する必要があります。[LINE Messaging API SDK](/docs/messaging-api/line-bot-sdk/)には署名を検証する機能が用意されており、各言語のSDKの手順に沿って組み込むことで、この処理を実装しやすくなります。詳しくは、『Messaging APIドキュメント』の「[Webhookの署名を検証する](/docs/messaging-api/verify-webhook-signature/)」を参照してください。

その後、SDKの開発方法にも変化がありました。2023年7月5日に[LINE OpenAPIを公開](/news/2023/07/05/open-api/)し、まずはJava、Python、PHPのSDKを、OpenAPIの定義に基づくものへ移行しました。

APIのパスやパラメータ、リクエスト、レスポンスの形式を共通の仕様として定義し、その定義からSDKのコードを生成することで、新しいAPIの追加や既存APIの更新を、より迅速かつ確実にSDKへ反映できるようになりました。具体的な更新の流れは、Tips記事「[Messaging APIの新機能がSDKに反映されるまでのプロセス](/tips/2026/04/23/messaging-api-sdk/)」で紹介しています。

この定義はSDK以外にも活用できます。たとえば [PostmanにLINE OpenAPIを読み込んでMessaging APIを試す](/tips/2026/11/12/messaging-api-postman/)こともできます。

## これからも開発しやすいプラットフォームへ

今回、Messaging APIを中心に振り返りましたが、その間にLINE Developersコンソールも変わってきました。冒頭の緑色の画面から、黒を基調とした画面、白を基調とした画面、さらに再デザインを経て、現在の姿になっています。こちらの変遷も、いつか別の機会に紹介できればと思います。

BOT API TrialからMessaging APIへの大きな転換では、内部のしくみに由来する指定を減らし、開発者が実現したい操作を分かりやすく記述できるAPIへと見直しました。その後もSDKやドキュメント、開発ツールの改善を重ねています。

これからも、すでに利用してくださっているみなさんの開発や運用に配慮しながら、新機能の追加や既存機能の改善を続けていきたいと思います。

最近では、2026年11月25日に[Flex Message Simulatorをリニューアルしました](/news/2026/11/25/flex-message-simulator-redesign/)。まだ触っていない方は、ぜひ[新しいFlex Message Simulator](/flex-simulator/)も試してみてください。

  :::style
  html .default .shiki span {color: var(--shiki-default);background: var(--shiki-default-bg);font-style: var(--shiki-default-font-style);font-weight: var(--shiki-default-font-weight);text-decoration: var(--shiki-default-text-decoration);}html .shiki span {color: var(--shiki-default);background: var(--shiki-default-bg);font-style: var(--shiki-default-font-style);font-weight: var(--shiki-default-font-weight);text-decoration: var(--shiki-default-text-decoration);}
  :::

  :::tags{tags="messaging-api" lang="en" section="tips"}

  :::
::
