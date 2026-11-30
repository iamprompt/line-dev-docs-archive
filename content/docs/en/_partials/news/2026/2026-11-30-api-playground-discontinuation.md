---
title: API Playground in the Messaging API reference has been discontinued
navigation: true
description: >-
  As announced on November 13, 2026, we discontinued API Playground in the
  Messaging API reference on November 30, 2026.
meta: >-
  {"date":"2026-11-30 00:00 UTC","tags":"messaging-api,
  end-of-life","locale":"en"}
path: /en/_partials/news/2026/2026-11-30-api-playground-discontinuation
__hash__: '-FTdKLVoV39lmnt4c8WZBPqAcUSjpXIw94eV0eh0kZU'
seo:
  title: API Playground in the Messaging API reference has been discontinued
  description: >-
    As announced on November 13, 2026, we discontinued API Playground in the
    Messaging API reference on November 30, 2026.
---

As announced on [November 13, 2026](/news/2026/11/13/api-playground-discontinuation/), we discontinued API Playground in the [Messaging API reference](/reference/messaging-api/) on November 30, 2026.

### Discontinuation date

November 30, 2026

### Details

Previously, you could use API Playground to try the Messaging API directly in your browser, but we've discontinued it after reviewing its usage and the security requirements for its continued operation.

This discontinuation doesn't affect the Messaging API itself.

### How to try the Messaging API

To try the Messaging API going forward, use tools such as `curl` to send API requests. Refer to the request examples for each endpoint in the [Messaging API reference](/reference/messaging-api/).

Once you set credentials such as channel access tokens in environment variables, you can reference them repeatedly in `curl` commands run in the same terminal session. The following example for shells such as bash or zsh uses a channel access token set in the `CHANNEL_ACCESS_TOKEN` environment variable to call the [Get the target limit for sending messages this month](/reference/messaging-api/#get-quota) endpoint:

```sh
export CHANNEL_ACCESS_TOKEN="{channel access token}"

curl -X GET https://api.line.me/v2/bot/message/quota \
-H "Authorization: Bearer $CHANNEL_ACCESS_TOKEN"
```

We apologize for any inconvenience this may cause API Playground users. Thank you for your understanding.
