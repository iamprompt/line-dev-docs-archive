---
title: Messaging APIで獲得日からの利用日数を指定してクーポンを作成できるようになりました
navigation: true
description: Messaging APIでクーポンを作成する際に、ユーザーがクーポンを獲得した日を基準として、利用期間が終了する日までの日数を指定できるようになりました。
meta: >-
  {"date":"2026-12-03 00:00 UTC","tags":"messaging-api,
  line-official-account","locale":"ja"}
path: /ja/_partials/news/2026/2026-12-03-coupon-validity-period
__hash__: eL3a1FIkbvC-_8QLiPUq4HXluAhOxGZ3_Vr14lkBc0U
seo:
  title: Messaging APIで獲得日からの利用日数を指定してクーポンを作成できるようになりました
  description: >-
    Messaging
    APIでクーポンを作成する際に、ユーザーがクーポンを獲得した日を基準として、利用期間が終了する日までの日数を指定できるようになりました。
---

Messaging APIでクーポンを作成する際に、ユーザーがクーポンを獲得した日を基準として、利用期間が終了する日までの日数を指定できるようになりました。

たとえば、獲得した日の2週間後まで使えるクーポンや、今月末まで獲得できて、獲得から7日後まで利用できるクーポンなどを作成できます。

![](/media/messaging-api/coupon/several-coupons.webp)

### クーポンの利用期間を設定する

クーポンの利用期間は、クーポンの作成時に次の3通りで設定できます。

1. 「2030年8月31日まで使える」のように、利用期間の終了日時（`endTimestamp`）を指定する
2. 「獲得した日の2週間後まで使える」のように、ユーザーがクーポンを獲得した日を基準として、利用期間が終了する日までの日数（`expirationDay`）を指定する
3. 「クーポンは2030年12月31日まで獲得できて、獲得した日の7日後まで使える」のように、獲得期限（`acquireEndTimestamp`）を設けた上で、ユーザーがクーポンを獲得した日を基準として、利用期間が終了する日までの日数（`expirationDay`）を指定する

なお、獲得や利用に期限を設けないクーポンも作成可能です。

たとえば、方法3のように2030年12月31日まで獲得できて、獲得した日の7日後まで使えるクーポンは、次のリクエストで作成できます。

```sh
curl -v -X POST https://api.line.me/v2/bot/coupon \
-H 'Authorization: Bearer {channel access token}' \
-H 'Content-Type: application/json' \
-d '
{
  "title": "友だち限定クーポン",
  "description": "クーポンを使用するには、この画面をスタッフに提示してください。",
  "reward": {
    "type": "discount",
    "priceInfo": {
      "type": "fixed",
      "fixedAmount": 100
    }
  },
  "acquisitionCondition": {
    "type": "normal"
  },
  "startTimestamp": 0,
  "acquireEndTimestamp": 1924959599,
  "expirationDay": 7,
  "imageUrl": "https://developers.line.biz/media/messaging-api/coupon/sample-coupon-image-100-yen-off.jpg",
  "timezone": "ASIA_TOKYO",
  "visibility": "UNLISTED",
  "maxUseCountPerTicket": 1
}'
```

詳しくは、『Messaging APIドキュメント』の「[クーポンを作成してユーザーに送る](/docs/messaging-api/send-coupons-to-users/)」を参照してください。

### LINE Messaging API SDKの更新について

今回の変更に伴う[LINE Messaging API SDK](/docs/messaging-api/line-bot-sdk/)の更新状況については、それぞれのSDKのリリースノートを参照してください。
