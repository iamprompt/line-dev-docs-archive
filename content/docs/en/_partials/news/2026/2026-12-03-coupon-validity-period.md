---
title: >-
  With the Messaging API, you can now create coupons that expire a set number of
  days after acquisition
navigation: true
description: >-
  When you create a coupon with the Messaging API, you can now set it to expire
  a set number of days after a user acquires it.
meta: >-
  {"date":"2026-12-03 00:00 UTC","tags":"messaging-api,
  line-official-account","locale":"en"}
path: /en/_partials/news/2026/2026-12-03-coupon-validity-period
__hash__: zJhbPfL9crsBbq-EhbQORnQ0GsyNYa4BFWVOfA1mQJg
seo:
  title: >-
    With the Messaging API, you can now create coupons that expire a set number
    of days after acquisition
  description: >-
    When you create a coupon with the Messaging API, you can now set it to
    expire a set number of days after a user acquires it.
---

When you create a coupon with the Messaging API, you can now set it to expire a set number of days after a user acquires it.

For example, you can create a coupon that's valid through the end of the day two weeks after acquisition, or one that users can acquire through the end of this month and use through the end of the seventh day after acquisition.

![](/media/messaging-api/coupon/several-coupons.webp)

### Set the coupon validity period

You can set the coupon validity period in three ways when you create a coupon.

1. Set a fixed end date and time (`endTimestamp`). For example, you can make the coupon valid through August 31, 2030.
2. Set the number of days from the acquisition date to the last day users can use the coupon (`expirationDay`). For example, users can use the coupon through the end of the day two weeks after they acquire it.
3. Set a claim deadline (`acquireEndTimestamp`) and the number of days from the acquisition date to the last day users can use the coupon (`expirationDay`). For example, users can acquire the coupon through December 31, 2030, and use it through the end of the seventh day after they acquire it.

You can also create coupons with no claim or usage deadline.

For example, the following request creates a coupon that users can acquire through December 31, 2030, and use through the end of the seventh day after they acquire it, as described in option 3.

```sh
curl -v -X POST https://api.line.me/v2/bot/coupon \
-H 'Authorization: Bearer {channel access token}' \
-H 'Content-Type: application/json' \
-d '
{
  "title": "Friends-only coupon",
  "description": "To use this coupon, present this screen to the staff.",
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

For more information, see [Create coupons and send them to users](/docs/messaging-api/send-coupons-to-users/) in the Messaging API documentation.

### LINE Messaging API SDK updates

For the update status of each [LINE Messaging API SDK](/docs/messaging-api/line-bot-sdk/), see its release notes.
