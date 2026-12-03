---
title: >-
  A look back at LINE Developers products through the evolution of the Messaging
  API
navigation: true
description: Hello! I'm an old-timer who loves reminiscing.
meta: >-
  {"date":"2026-12-03 00:00
  UTC","tags":"messaging-api","locale":"en","sidebar":false}
path: /en/tips/2026/12/03/developers-products-history
__hash__: tQBsggBRtK7oRELAlCY0TcPwMjuGSUqBJf28eMTe_z4
seo:
  title: >-
    A look back at LINE Developers products through the evolution of the
    Messaging API
  description: Hello! I'm an old-timer who loves reminiscing.
---

::Tips
# :page-title

  :::display-date{date="2026/12/03" .!mb-20}

  :::

Hello! I'm an old-timer who loves reminiscing.

This time, I'm taking a short break from the usual development tips to look back at how the Messaging API took its current shape. Starting with the API interface, I'll walk through how the LINE Developers products that support development, including SDKs and documentation, have evolved.

## It started with a console for selected partners

The LINE Developers Console already existed in 2013. Back then, however, it was available only to selected partner companies that had agreements with LINE Corporation.

![The LINE Developers Console at the time, with its green header](/media/tips/2026/history-origin.png)

This is what the LINE Developers Console looked like back then. It has quite a different feel from today's console, doesn't it?

The turning point came at LINE CONFERENCE TOKYO 2016, held on March 24, 2016. At the conference, LINE announced its strategy to open up the platform and connect users with businesses, as part of its move to become a business platform.

Then, on April 7 of the same year, we launched the BOT API Trial Account, the predecessor to today's Messaging API, for 10,000 developers. This enabled more developers to build bots that ran on LINE.

## BOT API Trial: the predecessor to the Messaging API

Let's start by looking at a request to send a sticker using the API at the time.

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

In this example, `toChannel` and `eventType` use mysterious fixed values (magic numbers). The `8` in `contentType: 8` is another magic number, this time for the message type. Sticker information was also specified using fields such as `STKPKGID` and `STKID`, whose names aren't easy to understand at a glance.

The API had this structure because the BOT API at the time used an existing system for delivering events between channels.

![](/media/tips/2026/history-diagram-trialbot.png)

(This is a conceptual diagram explaining how messages were delivered. It doesn't precisely represent the actual internal architecture at the time.)

When a developer's server sent an event to the channel for sending messages, its content was delivered to the user as a LINE message. In the other direction, messages from users were passed to the developer's server through the channel for receiving messages.

(Yes, these are the same "channels" you use every day.)

In other words, the operation developers wanted to perform—"send a message"—was implemented internally as "send a specific type of event to a specific channel". That was what `toChannel` and `eventType` were for.

Reusing the existing system allowed us to provide the API, but it also meant developers had to work with values that came from its internal mechanisms. There was a lot to learn before using the API, and there was room to make it easier to use.

To help with this, we also released the Trial Bot SDK on April 15 of the same year. By handling request construction, the SDK reduced the need for developers to deal with these details directly.

## Just six months later: a new Messaging API that set the foundation for today

On September 29, 2016, about six months after the BOT API Trial Account became available, we [released the Messaging API](/news/2016/09/29/msg-api-updated/). With this release, we substantially redesigned the API interface to make it easier to use.

Today, a request to send a sticker as a [push message](/reference/messaging-api/#send-push-message) looks like this:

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

Set `type` to `sticker`, then provide the `packageId` and `stickerId` of the sticker you want to send. Compared with the earlier example, it's much easier to see what the request does, isn't it?

Here are the main changes:

| Item                                | BOT API Trial                                      | Messaging API format that laid the foundation for today's API |
| ----------------------------------- | -------------------------------------------------- | ------------------------------------------------------------- |
| Specifying the operation            | Use `eventType` and other fields with `/v1/events` | Use a path for the operation, such as `/v2/bot/message/push`  |
| Authentication                      | Custom `X-LINE-ChannelToken` header                | Standard `Authorization: Bearer …` header                     |
| Specifying the internal destination | A fixed `toChannel` value is required              | No need to specify `toChannel`                                |
| Message type                        | A number, such as `contentType: 8`                 | A string, such as `type: "sticker"`                           |
| Sticker field names                 | `STKPKGID`, `STKID`                                | `packageId`, `stickerId`                                      |

This change was made possible by a conversion component that connected the new API format with the format used by the existing channel event delivery system.

![](/media/tips/2026/history-diagram-messaging-api.png)

(This is a conceptual diagram explaining how messages were delivered. It doesn't precisely represent the actual internal architecture at the time.)

The conversion layer translated requests from developers into the internal event format and passed them to the existing delivery system. This allowed developers to send messages in a simple, clear way without having to think about internal destinations or event types.

The diagram shows the architecture when the Messaging API first launched. Today, messages are processed more efficiently through a system that no longer uses this channel event delivery system. The internal implementation has continued to evolve while maintaining the API interface.

## SDKs and documentation evolved alongside the API

With the release of the Messaging API, we redesigned and reorganized the API reference, and developed overview and getting-started documentation. We also released SDKs for the new API. Because the API structure had changed, we changed the SDK interfaces as well.

The simpler API made it easier to write requests directly with an HTTP client, even without an SDK. But SDKs have roles beyond constructing requests. One of those is verifying webhook signatures.

When a webhook arrives at your bot server, you need to verify that it was sent by the LINE Platform and hasn't been tampered with in transit. The [LINE Messaging API SDKs](/docs/messaging-api/line-bot-sdk/) include signature verification functionality. Following the instructions for your language's SDK makes this easier to implement. For more information, see [Verify webhook signature](/docs/messaging-api/verify-webhook-signature/) in the Messaging API documentation.

Later, the way we developed the SDKs changed too. With [the release of LINE OpenAPI](/news/2023/07/05/open-api/) on July 5, 2023, we switched to SDKs built from its definitions, starting with Java, Python, and PHP.

By defining API paths, parameters, and request and response formats in a shared specification and generating SDK code from those definitions, we became able to incorporate new APIs and updates to existing APIs into the SDKs more quickly and reliably. The Tips article [The process of reflecting new Messaging API features in SDKs](/tips/2026/04/23/messaging-api-sdk/) describes this update process in detail.

These definitions can also be used beyond SDKs. For example, you can [import LINE OpenAPI into Postman to try the Messaging API](/tips/2026/11/12/messaging-api-postman/).

## Continuing to make the platform easier to develop on

Although this article has focused on the Messaging API, the LINE Developers Console has also changed over the years. From the green interface shown at the start, it moved to a predominantly black design, then a predominantly white one, followed by another redesign that brought it to its current form. I hope to share that history another time.

The major transition from BOT API Trial to the Messaging API reduced the need to specify values tied to internal mechanisms and made it easier for developers to express the operations they wanted to perform. Since then, we've continued to improve the SDKs, documentation, and development tools.

We plan to keep adding new features and improving existing ones, while taking into account the development and operational needs of everyone already using the platform.

Most recently, on November 25, 2026, we [redesigned the Flex Message Simulator](/news/2026/11/25/flex-message-simulator-redesign/). If you haven't tried it yet, give the [new Flex Message Simulator](/flex-simulator/) a try.

  :::style
  html .default .shiki span {color: var(--shiki-default);background: var(--shiki-default-bg);font-style: var(--shiki-default-font-style);font-weight: var(--shiki-default-font-weight);text-decoration: var(--shiki-default-text-decoration);}html .shiki span {color: var(--shiki-default);background: var(--shiki-default-bg);font-style: var(--shiki-default-font-style);font-weight: var(--shiki-default-font-weight);text-decoration: var(--shiki-default-text-decoration);}
  :::

  :::tags{tags="messaging-api" lang="en" section="tips"}

  :::
::
