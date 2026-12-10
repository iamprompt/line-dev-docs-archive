---
title: LIFF PlaygroundでAPIを試してみよう！
navigation: true
description: こんにちは！テクニカルサポートを担当している岡です。
meta: '{"date":"2026-12-10 00:00 UTC","tags":"liff","locale":"ja","sidebar":false}'
path: /ja/tips/2026/12/10/play-in-liff-playground
__hash__: gG09mXU6mA6EZmy1vtYgDZLi1jLZ-F1VmYm95eBJfOY
seo:
  title: LIFF PlaygroundでAPIを試してみよう！
  description: こんにちは！テクニカルサポートを担当している岡です。
---

::Tips
# :page-title

  :::display-date{date="2026/12/10" .!mb-20}

  :::

こんにちは！テクニカルサポートを担当している岡です。

LIFFアプリの動作を確かめたいとき、APIの結果を手早く見られる「LIFF Playground」が便利です。今回のTipsでは、LIFF Playgroundの画面の見方と試し方を紹介します。

## LIFF Playgroundとは

LIFF Playgroundは、LIFFの基本機能やAPIの動作を、コードを書かずに確認できる開発者向けツールです。

以下のURLからアクセスすることができます。

- [https://liff.line.me/1656508316-k7jNojXm](https://liff.line.me/1656508316-k7jNojXm){rel="[\"nofollow\"]"}

## まずは画面を見てみよう

ここでは、LINEアプリをインストール済みのスマートフォンを使用します。

Chromeなどの外部ブラウザでLIFF Playgroundを開いてみましょう。「Client APIs」の下に各APIが表示されています。

![](/media/tips/2026/play-in-liff-playground-1.png){className="[\"border\",\"w-fix-440\"]"}

各APIには「DOCUMENT」と「RUN」があり、「DOCUMENT」を押すと仕様を解説したページが開きます。「RUN」を押すと、LIFF Playground上でAPIを実行できます。

ここでは、実行結果がわかりやすい`liff.isApiAvailable()`を試してみましょう。

## APIを実行する

各APIは、必要に応じて「Arguments」に引数を入力し、「RUN」ボタンを押すことで実行結果を確認できます。

`liff.isApiAvailable()`の「Arguments」に、存在するAPI名である`shareTargetPicker`を入力して「RUN」ボタンを押してみましょう。

![](/media/tips/2026/play-in-liff-playground-2.png){className="[\"border\",\"w-fix-440\"]"}

`shareTargetPicker`はLINEログインを完了させていないと使用できないため、ここでは`false`（使用できない）が返ってきました。

次に`liff.login()`の項目に移動し、「RUN」ボタンを押してLINEログイン画面に遷移します。認証情報を入れて、LINEログインを行いましょう。

![](/media/tips/2026/play-in-liff-playground-3.png){className="[\"border\",\"w-fix-440\"]"} ![](/media/tips/2026/play-in-liff-playground-4.png){className="[\"border\",\"w-fix-440\"]"}

LINEログインが完了すると、元のLIFF Playgroundの画面に戻ります。

この状態で再度、`liff.isApiAvailable()`の「Arguments」に、`shareTargetPicker`と入力して「RUN」ボタンを押してみましょう。

この状態では、LINEログインが完了しているため、`true`（使用できる）という結果が返ってきました。

![](/media/tips/2026/play-in-liff-playground-5.png){className="[\"border\",\"w-fix-440\"]"}

次に、存在しないAPI名である`test_api`を試しに入力して「RUN」ボタンを押してみましょう。

![](/media/tips/2026/play-in-liff-playground-6.png){className="[\"border\",\"w-fix-440\"]"}

存在しないAPI名を入力したので、`Unexpected API name.`という結果が返ってきました。

## おわりに

今回試したように、LIFF Playgroundを使えば、APIの引数や戻り値を手軽に確認できます。

試したいAPIについて、「Arguments」欄に引数が必要なのか、またどのような引数を入力すればいいのかについては、LIFF Playgroundの各APIの項目にある「DOCUMENT」ボタンを押すか、[LIFF APIリファレンス](/reference/liff/)をご参照ください。

APIによっては、「Login Required」や「LINE Client only」と表示されています。

これらは、LINEログインやLINEアプリ内での利用が必要であることを示しています。いずれも条件に合う環境でお試しください。

  :::tags{tags="liff" lang="en" section="tips"}

  :::
::
