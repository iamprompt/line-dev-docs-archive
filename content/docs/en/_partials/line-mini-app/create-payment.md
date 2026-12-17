---
title: Create Payment
navigation: true
description: ''
meta: '{}'
path: /en/_partials/line-mini-app/create-payment
__hash__: uBNadCCf3FugFOwxVXrAlCcTLtxpZt8GmXNdWMXNHpI
seo:
  description: ''
---

### liff.iap.createPayment()

Launches the app store payment confirmation screen (App Store, Google Play) and starts the purchase transaction.

#### Syntax

```javascript
liff.iap.createPayment({ productId, orderId });
```

#### Arguments

::parameter-table
  :::parameter-table-entry{required="true"}
  #undefined
  productId

  #undefined
  String

  Pre-defined [product ID](/docs/line-mini-app/in-app-purchase/iap-product-id/)
  :::

  :::parameter-table-entry{required="true"}
  #undefined
  orderId

  #undefined
  String

  Order ID obtained from the "[Reserve purchase](#reserve-purchase)" endpoint
  :::
::

#### Return value

Returns a `Promise<void>` object.

- Resolves if the purchase completes successfully.
- Rejects with an error object if the purchase is canceled, the payment is pending, or the purchase fails. Failures can occur due to a network issue, a problem on the user's device, or an internal error on the LINE Platform. For more information, see [Error response](#create-payment-error-response).

#### Error response

When the `Promise` is rejected, a [`LiffError`](/reference/liff/#liff-error-object) is passed. For more information about identifying errors, see [LIFF SDK errors](/reference/liff/#liff-errors) in the LIFF API reference.

The table shows examples of payment-related errors that can occur when you call this method.

| Error code         | Error message                                                    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------ | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `UNAUTHORIZED`     | `Need access_token for api call, Please login first`             | The user isn't logged in.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `FORBIDDEN`        | `In-App Purchase is not allowed in external browser`             | The method was executed in an external browser.                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `FORBIDDEN`        | `In-App Purchase is not allowed in this LIFF app`                | The LINE MINI App being run by the user doesn't support in-app purchase.                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `CANCELED`         | `Transaction was canceled.`                                      | The user canceled the purchase on the app store's payment confirmation screen.                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `STORE_ERROR`      | `An error occurred with the store.`                              | The app store encountered an error while processing the payment.                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `IAP_MODULE_ERROR` | `An internal error occurred within the in-app purchase module.`  | An internal error occurred while processing the payment. Depending on the version of the LINE app, you may also receive this error code in these cases.  - A pending Google Play payment at a convenience store on Android in LINE versions earlier than 26.13 - Certain store errors on iOS in LINE versions 26.12 or later and earlier than 26.14 - Cancellation in LINE for iOS 26.15.0 or later when the user closes the App Store payment confirmation screen for a purchase eligible for the Mini Apps Partner Program |
| `PENDING`          | `The store payment resulted in a transaction status of pending.` | The store payment is pending. For example, the App Store may be waiting for parental approval, or Google Play may be waiting for payment at a convenience store (LINE 26.13 or later on Android).                                                                                                                                                                                                                                                                                                                            |

A payment can complete after the `Promise` is rejected. When the payment completes, the LINE Platform sends a [purchase complete event](#purchase-complete-event) by webhook. Wait for this event before treating the purchase as complete.
