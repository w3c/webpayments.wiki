Status: Notes initiated by Ian Jacobs. Edits by WG participants welcome, as well as comments by anyone to public-payments-wg@w3.org. These notes are for discussion and do not represent the consensus of the Web Payments Working Group.

# Definitions

## Types of Payment Apps

* **browser-based payment app**: a payment application that runs in a browser (or other Web-based user agent).
* **Web technology-based payment app**: either a browser-based payment app or a payment application that runs in a Web-based operating system (e.g., FirefoxOS).
* **native payment app**: a payment application built with the operating system default technology stack that uses non-Web technologies.
* **hybrid payment app**: a native payment app that is developed partly with client-side Web technologies.

## Payment Method Support

* **supported payment method**: a payment method a payment app can be configured to support.
* **enabled payment method**: a payment method a payment app has been configured to support.
* **unsupported payment method**: a payment method a payment app cannot be configured to support.

# Scope of this document

* This document is limited to discussion of browser-based payment apps. 
* This document does not discuss the computation of the intersection of payment methods accepted by the merchant and payment methods supported by the user's payment apps.

# Payment App Lifecycle

## Registration and update

* During registration and update, a payment app must provide the following information:
  * Supported payment methods
  * Enabled payment methods
* The payment app may declare unsupported payment methods

## Unregistration

# Payment App Selection by the user

# Payment App Invocation by the user agent

## Input requirements

## Output requirements

# See also

* [Payment apps](https://w3c.github.io/webpayments/proposals/paymentapps/payment-apps.html) unofficial draft by Adrian Hope-Bailie.

