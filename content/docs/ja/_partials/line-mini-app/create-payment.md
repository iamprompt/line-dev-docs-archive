---
title: Create Payment
navigation: true
description: ''
meta: '{}'
path: /ja/_partials/line-mini-app/create-payment
__hash__: E8GcQB82K6oIh9gGYw27ffb9wrF6wE7bOcXk5RWFW0k
seo:
  description: ''
---

### liff.iap.createPayment()

アプリストア（App Store、Google Play）の決済確認画面を起動し、購入処理を開始します。

#### 構文

```javascript
liff.iap.createPayment({ productId, orderId });
```

#### 引数

::parameter-table
  :::parameter-table-entry{required="true"}
  #undefined
  productId

  #undefined
  string

  事前に定義済みの[プロダクトID](/docs/line-mini-app/in-app-purchase/iap-product-id/)
  :::

  :::parameter-table-entry{required="true"}
  #undefined
  orderId

  #undefined
  String

  「[購入処理を予約する](#reserve-purchase)」エンドポイントで取得した注文ID
  :::
::

#### 戻り値

`Promise<void>`オブジェクトが返されます。

- 購入が正常に完了するとresolveされます。
- 購入がキャンセルされた場合、決済が保留になった場合、または購入処理が失敗した場合は、エラーオブジェクトを伴ってrejectされます。購入処理が失敗する原因には、ネットワーク上の問題、ユーザー端末の問題、LINEプラットフォームの内部エラーなどがあります。詳しくは、「[エラーレスポンス](#create-payment-error-response)」を参照してください。

#### エラーレスポンス

`Promise`が`reject`されたときは、[`LiffError`](/reference/liff/#liff-error-object)が渡されます。エラーの識別方法について詳しくは、『LIFF APIリファレンス』の「[LIFF SDKのエラー](/reference/liff/#liff-errors)」を参照してください。

決済に関連して、次のようなエラーが発生することがあります。

| エラーコード             | エラーメッセージ                                                         | 説明                                                                                                                                                                                                                                                        |
| ------------------ | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `UNAUTHORIZED`     | `Need access_token for api call, Please login first`             | ユーザーがログインしていません。                                                                                                                                                                                                                                          |
| `FORBIDDEN`        | `In-App Purchase is not allowed in external browser`             | メソッドが外部ブラウザで実行されました。                                                                                                                                                                                                                                      |
| `FORBIDDEN`        | `In-App Purchase is not allowed in this LIFF app`                | ユーザーが実行したLINEミニアプリがアプリ内課金をサポートしていません。                                                                                                                                                                                                                     |
| `CANCELED`         | `Transaction was canceled.`                                      | ユーザーがアプリストアの決済確認画面で購入をキャンセルしました。                                                                                                                                                                                                                          |
| `STORE_ERROR`      | `An error occurred with the store.`                              | 決済処理中にアプリストア側でエラーが発生しました。                                                                                                                                                                                                                                 |
| `IAP_MODULE_ERROR` | `An internal error occurred within the in-app purchase module.`  | 決済処理中に内部エラーが発生しました。LINEアプリのバージョンによっては、次の場合にもこのエラーコードが返されます。  - Android版LINE 26.13未満で、Google Playのコンビニ払いが保留になっている場合 - iOS版LINE 26.12以上26.14未満で、一部のストアエラーが発生した場合 - iOS版LINE 26.15.0以降で、ユーザーがApp Storeの決済確認画面を閉じてMini Apps Partner Programの対象となる購入をキャンセルした場合 |
| `PENDING`          | `The store payment resulted in a transaction status of pending.` | ストアで決済が保留になっています。たとえば、App Storeで保護者の承認を待っている場合や、Android版LINE 26.13以降でGoogle Playのコンビニ払いが完了していない場合です。                                                                                                                                                      |

`Promise`がrejectされた後に決済が完了することがあります。決済が完了すると、[購入完了イベント](#purchase-complete-event)がWebhookで送信されます。購入完了イベントを受信してから、購入が完了したと判断してください。
