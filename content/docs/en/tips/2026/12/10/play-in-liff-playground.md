---
title: Try out the LIFF APIs in LIFF Playground!
navigation: true
description: Hello! I’m Oka from the Technical Support team.
meta: '{"date":"2026-12-10 00:00 UTC","tags":"liff","locale":"en","sidebar":false}'
path: /en/tips/2026/12/10/play-in-liff-playground
__hash__: k3IQ0zjLXDT1mqsO-cxhNpzna4Z1mdQBxkVnUSRiyAY
seo:
  title: Try out the LIFF APIs in LIFF Playground!
  description: Hello! I’m Oka from the Technical Support team.
---

::Tips
# :page-title

  :::display-date{date="2026/12/10" .!mb-20}

  :::

Hello! I’m Oka from the Technical Support team.

When you want to verify how your LIFF app behaves, "LIFF Playground" is a handy tool for quickly checking API results. In this tip, I’ll walk you through the LIFF Playground interface and show you how to use it.

## What is LIFF Playground?

LIFF Playground is a developer tool that allows you to test core LIFF features and API behavior without writing any code.

You can access it via the following URL:

- [https://liff.line.me/1656508316-k7jNojXm](https://liff.line.me/1656508316-k7jNojXm){rel="[\"nofollow\"]"}

## Getting started: Exploring the interface

For this, please use a smartphone that has the LINE app installed.

Open LIFF Playground in an external browser such as Chrome. You will see a list of APIs under the "Client APIs" section.

![](/media/tips/2026/play-in-liff-playground-1.png){className="[\"border\",\"w-fix-440\"]"}

Each API includes "DOCUMENT" and "RUN" options. Clicking "DOCUMENT" opens a page explaining the specifications, while clicking "RUN" allows you to execute the API within the LIFF Playground.

Let’s try `liff.isApiAvailable()`, which provides a clear, easy-to-understand execution result.

## Executing an API

For each API, you can enter any required arguments into the "Arguments" field and then click the "RUN" button to see the result.

Try entering `shareTargetPicker`—a valid API name—into the "Arguments" field for `liff.isApiAvailable()` and click "RUN".

![](/media/tips/2026/play-in-liff-playground-2.png){className="[\"border\",\"w-fix-440\"]"}

Since `shareTargetPicker` requires a completed LINE Login, the result returned is `false` (indicating it is currently unavailable).

Next, navigate to the `liff.login()` section and click "RUN". This will take you to the LINE Login screen, where you can enter your credentials to log in.

![](/media/tips/2026/play-in-liff-playground-3.png){className="[\"border\",\"w-fix-440\"]"} ![](/media/tips/2026/play-in-liff-playground-4.png){className="[\"border\",\"w-fix-440\"]"}

Once the LINE Login process is complete, you will be returned to the original LIFF Playground screen.

In this state, try entering `shareTargetPicker` into the "Arguments" field for `liff.isApiAvailable()` again and clicking the "RUN" button.

Since the LINE Login process is already complete, the result should be `true` (indicating that the API is available).

![](/media/tips/2026/play-in-liff-playground-5.png){className="[\"border\",\"w-fix-440\"]"}

Next, try entering `test_api`—an API name that does not exist—and click the "RUN" button.

![](/media/tips/2026/play-in-liff-playground-6.png){className="[\"border\",\"w-fix-440\"]"}

Because you entered an invalid API name, `Unexpected API name.` is returned.

## Wrap-up

As demonstrated here, you can use LIFF Playground to easily check the arguments and return values ​​for various APIs.

To determine whether an API requires arguments—and what those arguments should be—you can click the "DOCUMENT" button next to each API entry in LIFF Playground, or refer to the [LIFF API reference](/reference/liff/).

Some APIs may be labeled as "Login Required" or "LINE Client only".

These labels indicate that the API requires a LINE Login or must be used within the LINE app. Please ensure you are in an environment that meets these requirements when testing them.

  :::tags{tags="liff" lang="en" section="tips"}

  :::
::
