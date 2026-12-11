---
title: List of items requiring re-review when updating your verified MINI App
navigation: true
description: >-
  As long as your LINE MINI App updates don't involve making changes to the
  specified core information, you don't need to undergo another review process.
meta: '{"tags":null,"author":null,"last_updated":null,"source_language":"en"}'
path: /en/docs/line-mini-app/service/update-service
__hash__: 5-Y1fjx80tu-VFTCK-uVB96YrygaByzpNLdGSCWOZ9A
seo:
  title: List of items requiring re-review when updating your verified MINI App
  description: >-
    As long as your LINE MINI App updates don't involve making changes to the
    specified core information, you don't need to undergo another review
    process.
---

# :page-title

:markdown-controlsThis page explains when updates to a verified MINI App require a re-review, which items are subject to re-review, and what to consider when updating the endpoint URL for Published, including exceptions.

## Items requiring a re-review

If you update the following information in the [LINE Developers Console](/console/) after your LINE MINI App becomes a verified MINI App, a re-review is required. All other information can be freely updated without a review.

| LINE MINI App channel tab | Information requiring re-review                                                                                                                                                    |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Basic settings            | - Channel icon - Channel name - Channel description - Email address - Privacy policy URL - Terms of use URL - Localization (multi-language support) - Linked LINE Official Account |
| Web app settings          | - shareTargetPicker - Channel consent simplification (*1) - Endpoint URL for Published (*2) - Scopes - Add friend option                                                           |
| Business information      | - Service company information - Development company information - Provider information                                                                                             |
| Contact information       | All information                                                                                                                                                                    |
| Service message template  | All information                                                                                                                                                                    |
| In-app purchase           | Information within the **Apply to use in-app purchase** tab (*3)                                                                                                                   |

*1 The "Channel consent simplification" feature can be updated only for LINE MINI App channels in Japan that were created before [January 8, 2026](/news/2026/01/08/channel-consent-simplification/).  
 *2 When you update the endpoint URL for Published, the updated URL takes effect immediately. For more information, see [Notes on updating the endpoint URL for Published](#update-endpoint-urls).  
 *3 If you update in-app purchase information, re-review for in-app purchase is also required.

Re-review isn't required for changes that don't involve settings in the LINE Developers Console. However, when updating the service content or features, make sure that you have complied with the [LINE MINI App Policy](https://terms2.line.me/LINE_MINI_App?lang=en){rel="[\"nofollow\"]"}.

If you would like to check whether or not your updates can be published as a LINE MINI App, see [Is there a way to check whether update details can be published when updating the service content or features of a verified MINI App?](https://help.linebiz.com/lineadshelp/s/article/L000002146?language=ja){rel="[\"nofollow\"]"} (only available in Japanese) in LINE for Business.

If we find any expressions that we deem inappropriate in the released LINE MINI App (including all content and creatives delivered), you're required to take immediate action to correct them. Failure to do so may result in penalties. For more information, see Penalties in the [LINE MINI App Policy](https://terms2.line.me/LINE_MINI_App?lang=en){rel="[\"nofollow\"]"}.

For more information about requesting a re-review, see [Submitting LINE MINI App](/docs/line-mini-app/submit/submission-guide/).

## Notes on updating the endpoint URL for Published

As a general rule, a re-review is required when updating the endpoint URL for Published.

However, when you edit the endpoint URL for Published on the **Web app settings** tab and click **Update**, the change takes effect immediately in the currently published LINE MINI App, regardless of the review status.

Before updating the endpoint URL for Published, make sure that the content is ready to be made public to users.

### Cases where a re-review isn't required

A re-review isn't required if you temporarily change the endpoint URL for Published for a legitimate reason, such as system maintenance or a service outage, and then revert to the original URL.

In these cases, neither switching to a temporary URL nor reverting to the original URL requires a re-review.

### Procedures for requesting a re-review

When applying for a re-review, ensure that the endpoint URL for Review points to the new page.

Update the endpoint URL for Published only after the review has been approved.
