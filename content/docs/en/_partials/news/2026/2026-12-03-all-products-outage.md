---
title: '[Resolved] Notice about service outage for the LINE Platform'
navigation: true
description: >-
  We would like to inform you about a service outage regarding the LINE
  Platform. The issue has now been resolved. We sincerely apologize for any
  inconvenience that this may have caused.
meta: >-
  {"date":"2026-12-03 01:00 UTC","tags":"outage-report, line-platform,
  line-login, liff, line-mini-app, messaging-api, console","locale":"en"}
path: /en/_partials/news/2026/2026-12-03-all-products-outage
__hash__: K5o66FWm5lqwyA0blsZKebPVlAKatovdHs5iE92DL9w
seo:
  title: '[Resolved] Notice about service outage for the LINE Platform'
  description: >-
    We would like to inform you about a service outage regarding the LINE
    Platform. The issue has now been resolved. We sincerely apologize for any
    inconvenience that this may have caused.
---

We would like to inform you about a service outage regarding the LINE Platform. The issue has now been resolved. We sincerely apologize for any inconvenience that this may have caused.

### Date and time of outage

December 2, 2026 around 17:20 - around 17:42 (UTC+9)

### Cause of the outage

Network failure

### Impact

- Messaging API
- LINE Login
- LIFF/LINE MINI App
- LINE Developers Console

### Details

These are the main impacts per product:

- [Messaging API](#state-01-20261203)
- [LINE Login](#state-02-20261203)
- [LIFF/LINE MINI App](#state-03-20261203)
- [LINE Developers Console](#state-04-20261203)

#### Messaging API

- There were instances where sending webhook events was delayed or did not work properly.
- Some requests were not processed properly, resulting in errors with status code 5xx.

Due to this outage, the messages that were not properly sent even if the API requests succeeded, will not be counted as the LINE Official Account usage fees and the "number of sent messages" that can be confirmed in some way such as the [Get number of sent push messages](/reference/messaging-api/#get-number-of-push-messages) endpoint.

##### Retrying a failed API request

In some APIs, you can safely retry a request while preventing the same request from being accepted in duplicate by using a retry key (`X-Line-Retry-Key`) when an error with status code 5xx occurs or when the request times out.

For more information, see [Retry failed API requests](/docs/messaging-api/retrying-api-request/) and [Specify the retry key always](/docs/messaging-api/retrying-api-request/#apis-with-available-retry-keys) in the Messaging API documentation.

#### LINE Login

There were instances where LINE Login did not work properly.

#### LIFF/LINE MINI App

- There were instances where LIFF/LINE MINI App could not be used normally.
- There were instances where service messages were not sent per usual.

#### LINE Developers Console

There were instances where some features of the LINE Developers Console could not be used normally.

  
When an outage occurs, we post a preliminary report on the LINE API Status. For more information, see [Check the availability of the LINE Platform (LINE API Status)](/docs/basics/line-api-status/) in the LINE Platform basics.

We will continue to improve the quality of our services to prevent future outages. Thank you for your understanding.
