---
title: A look back at new features across LINE Developers products in 2026
navigation: true
description: Hello! I'm Furuki, a technical writer.
meta: >-
  {"date":"2026-12-17 00:00 UTC","tags":"line-mini-app, liff,
  messaging-api","locale":"en","sidebar":false}
path: /en/tips/2026/12/17/2026-feature-roundup
__hash__: yGCErv_g51yQmPOmQB_LiasNERma3GrY1tDANRJn0Xw
seo:
  title: A look back at new features across LINE Developers products in 2026
  description: Hello! I'm Furuki, a technical writer.
---

::Tips
# :page-title

  :::display-date{date="2026/12/17" .!mb-20}

  :::

Hello! I'm Furuki, a technical writer.

2026 is almost over. Here are my three picks from the new features announced this year on the LINE Developers site.

  :::toc

  :::

## 1. Sell digital content with in-app purchase (LINE MINI App)

In February, we [officially released the in-app purchase feature for LINE MINI Apps in Japan](/news/2026/02/19/line-mini-apps-in-app-purchase/).

Once you've completed the required steps, you can use the built-in in-app purchase feature to sell consumable digital content directly in your verified MINI App. Users can easily make purchases through the App Store or Google Play using a payment flow they already know.

**Related links**

- [In-app purchase overview](/docs/line-mini-app/in-app-purchase/overview/)
- [In-app purchase development guidelines](/docs/line-mini-app/in-app-purchase/iap-guidelines/)

## 2. Make it easier to add your account as a friend with `liff.requestFriendship()` (LIFF, LINE MINI App)

In March, we [added the `liff.requestFriendship()` method in LIFF v2.28.0](/news/2026/03/24/release-liff-2-28-0/). You can use this method to prompt users to add your LINE Official Account as a friend or unblock it without interrupting their use of the app. The prompt is more effective when users can see a clear benefit to adding your account as a friend. For example, after users check out or complete another process in the app, you can show the prompt and let them know they can receive coupons from your LINE Official Account.

The [`template` property added in LIFF v2.30.0](/news/2026/08/17/release-liff-2-30-0/) also lets you customize the message in the dialog. Choose from 15 templates, including "Coupons" and "Important announcements", to give users a clearer idea of what they'll get by adding the account as a friend.

  :::admonition
  ---
  title: Usage restrictions on older LIFF SDK versions
  type: note
  ---
  [Usage restrictions](/news/2026/11/24/liff-sdk-issue/) are in effect for LIFF SDK versions v2.20.0 through v2.31.0. Use LIFF SDK v2.31.1 or later.
  :::

**Related links**

- [Use the `liff.requestFriendship()` method to naturally prompt users to add your LINE Official Account as a friend or unblock it](/tips/2026/05/21/line-request-friendship/)
- [Show the benefits of adding your LINE Official Account as a friend with the `liff.requestFriendship()` `template` property](/tips/2026/09/03/liff-request-friendship/)
- [liff.requestFriendship()](/reference/liff/#request-friendship)

## 3. Retrieve rich menu statistics (Messaging API)

Since July, you've been able to [retrieve statistics for rich menus created using the Messaging API](/news/2026/07/01/rich-menu-insight/). You can see how often a rich menu was displayed and how many times users clicked each area. Use these numbers to compare performance before and after changing the layout or wording.

**Related links**

- [Get rich menu insight totals](/reference/messaging-api/#get-rich-menu-insight-summary)
- [Get rich menu insight by day](/reference/messaging-api/#get-rich-menu-insight-daily)

## Wrap-up

These are the three new features that stood out to me in the 2026 announcements. If any caught your interest, consider trying them in your own service.

For a broader look at this year's new features, check out the [list of announcements in the appendix](#feature-news-list).

**About the author**

Furuki is a technical writer for the [LINE Developers site](/) and organizes [Technical Writing Meetup](https://tw-meetup.connpass.com/){rel="[\"nofollow\"]"}, a community for technical writing.

## Appendix — 2026 feature announcements

The table lists major announcements about new features, enhancements, and tool improvements published on the LINE Developers site through December 16, 2026. Entries are ordered by publication date.

| Date               | Product                              | News title                                                                                                                                                                                |
| ------------------ | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| January 8, 2026    | LINE MINI App                        | [For new LINE MINI App channels in Japan, the "Channel consent simplification" feature is always enabled as of January 8, 2026](/news/2026/01/08/channel-consent-simplification/)         |
| January 21, 2026   | Messaging API, LINE Official Account | [Web traffic audiences using Tracking Tag are now available in the Messaging API](/news/2026/01/21/tracking-tag/)                                                                         |
| February 12, 2026  | LIFF, LINE MINI App                  | [Starting on 9 March 2026, edge-to-edge support in the Android version of LINE will affect the layout](/news/2026/02/12/edge-to-edge-support/)                                            |
| February 12, 2026  | LINE Developers site                 | [We've launched Tips for Developers on the LINE Developers site](/news/2026/02/12/tips-for-developers-launch/)                                                                            |
| February 19, 2026  | LINE MINI App                        | [In-app purchase feature for LINE MINI Apps in Japan has been officially released](/news/2026/02/19/line-mini-apps-in-app-purchase/)                                                      |
| March 11, 2026     | LINE MINI App                        | [As of March 11, 2026, anyone can now publish LINE MINI Apps in Taiwan and Thailand](/news/2026/03/11/line-mini-app/)                                                                     |
| March 24, 2026     | LIFF, LINE MINI App                  | [[Updated] LIFF v2.28.0 released](/news/2026/03/24/release-liff-2-28-0/)                                                                                                                  |
| April 8, 2026      | LINE Developers site                 | [The Markdown files for the LINE Developers site documentation are now available on GitHub](/news/2026/04/08/line-developers-docs-source/)                                                |
| May 19, 2026       | LIFF, LINE MINI App                  | [Changes to LIFF browser header specifications from LINE version 26.7.0](/news/2026/05/19/liff-browser/)                                                                                  |
| June 10, 2026      | LINE MINI App                        | [Verified MINI Apps in Japan can now link their LINE MINI App channels to Business Manager organizations](/news/2026/06/10/business-manager-link/)                                        |
| June 24, 2026      | LINE Developers Console              | [Developer accounts can now be deleted on the LINE Developers Console](/news/2026/06/24/delete-developer-account/)                                                                        |
| July 1, 2026       | Messaging API                        | [You can now retrieve statistics for rich menus created using the Messaging API](/news/2026/07/01/rich-menu-insight/)                                                                     |
| August 12, 2026    | Messaging API                        | [Users can now edit messages in group chats with a LINE Official Account](/news/2026/08/12/messaging-api-edit-event/)                                                                     |
| August 17, 2026    | LIFF, LINE MINI App                  | [[Updated] LIFF v2.30.0 released](/news/2026/08/17/release-liff-2-30-0/)                                                                                                                  |
| August 26, 2026    | LINE MINI App                        | [Users can now open LINE MINI Apps with the "Channel consent simplification" feature enabled more smoothly](/news/2026/08/26/line-mini-app-launch-flow/)                                  |
| September 2, 2026  | LINE MINI App                        | [[Updated] You can now use multiple LINE Official Accounts with the add friend option in LINE MINI Apps](/news/2026/09/02/add-friend-option/)                                             |
| September 10, 2026 | LINE MINI App                        | [Starting September 10, 2026, AI will be used to generate descriptions for LINE MINI Apps](/news/2026/09/10/line-mini-app-description/)                                                   |
| October 1, 2026    | LINE MINI App                        | [You can now apply for a program that reduces App Store fees for LINE MINI App in-app purchases](/news/2026/10/01/apple-mini-apps-partner-program/)                                       |
| October 27, 2026   | Messaging API                        | [In the Messaging API, the maximum number of characters for URIs specified in URI actions has been increased to 10,000](/news/2026/10/27/uri-action/)                                     |
| November 9, 2026   | LINE MINI App                        | [For the add friend option in LINE MINI Apps, we've resumed the feature to switch the LINE Official Account displayed on the channel consent screen](/news/2026/11/09/add-friend-option/) |
| November 10, 2026  | LINE MINI App                        | [Information displayed in search results for verified MINI Apps will change for users in Japan](/news/2026/11/10/mini-app-search/)                                                        |
| November 25, 2026  | Flex Message Simulator               | [Flex Message Simulator has been redesigned](/news/2026/11/25/flex-message-simulator-redesign/)                                                                                           |
| December 3, 2026   | Messaging API                        | [With the Messaging API, you can now create coupons that expire a set number of days after acquisition](/news/2026/12/03/coupon-validity-period/)                                         |

  :::tags
  ---
  tags: line-mini-app, liff, messaging-api
  lang: en
  section: tips
  ---
  :::
::
