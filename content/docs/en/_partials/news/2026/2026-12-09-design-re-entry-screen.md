---
title: >-
  We've published "Design screens for user re-entry" in the LINE MINI App
  documentation
navigation: true
description: >-
  We've published Design screens for user re-entry in the LINE MINI App
  documentation. This page explains recommended screen designs for when users
  re-enter a LINE MINI App with an invalid session or access it after a service
  or campaign has ended.
meta: '{"date":"2026-12-09 00:00 UTC","tags":"docs, line-mini-app","locale":"en"}'
path: /en/_partials/news/2026/2026-12-09-design-re-entry-screen
__hash__: x-flfLn0Hyib5Xu8qe8iArVuRVdGGR83xdW3LXa0SXE
seo:
  title: >-
    We've published "Design screens for user re-entry" in the LINE MINI App
    documentation
  description: >-
    We've published Design screens for user re-entry in the LINE MINI App
    documentation. This page explains recommended screen designs for when users
    re-enter a LINE MINI App with an invalid session or access it after a
    service or campaign has ended.
---

We've published [Design screens for user re-entry](/docs/line-mini-app/develop/design-re-entry-screen/) in the LINE MINI App documentation. This page explains recommended screen designs for when users re-enter a LINE MINI App with an invalid session or access it after a service or campaign has ended.

### Background

LINE MINI Apps are accessed repeatedly through various entry points beyond the initial launch path, such as history and favorites in the **MINI Apps** tab of the LINE app, as well as the [multi-tab view](/docs/line-mini-app/discover/builtin-features/#multi-tab-view).

However, when a user re-enters a LINE MINI App after its session has expired, or enters a LINE MINI App after a service or campaign has ended, an error-only screen may be displayed. Such screens prevent users from understanding the current situation, causing them to leave without taking further action.

The newly added page explains recommended screen design guidelines to help users understand the situation and choose their next action when re-entering a LINE MINI App.

### Main contents

The main contents of the new page are as follows. This page covers recommended designs and specific examples for two scenarios: when a session is invalid, and after a service or campaign has ended.

- [Handling re-entry with an invalid session](/docs/line-mini-app/develop/design-re-entry-screen/#handling-invalid-session)
  - [Show the current status and steps to resume](/docs/line-mini-app/develop/design-re-entry-screen/#show-status-and-resume-steps)
  - [Keep features that don't require authentication or a specific session available](/docs/line-mini-app/develop/design-re-entry-screen/#keep-session-independent-features)
- [Handling access after a service or campaign ends](/docs/line-mini-app/develop/design-re-entry-screen/#handling-ended-service-or-campaign)
  - [Provide an end notice page and next-action links](/docs/line-mini-app/develop/design-re-entry-screen/#provide-end-notice-and-next-actions)

If you develop or operate LINE MINI Apps, we encourage you to read this page and use it to review your screen designs for user re-entry and your operational workflows for ending services or campaigns.

We'll continue to improve the quality of the LINE Developers site and developer documentation to make it even easier for developers to build services using LINE MINI Apps.
