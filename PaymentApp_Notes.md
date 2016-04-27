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

## Payment App Status

* **registered payment app**: a payment app that the user has successfully registered with the browser.
* **unregistered payment app**: a payment app that is unknown to the browser, either because it has never been registered, or it has been unregistered.
* **enabled payment app**: a registered payment app with at least one enabled payment method.
* **ignored payment app**: a payment app that, per user configuration, the user agent does not display as matching and does not invoke for payment. A payment app may be ignored in some cases and not ignored in others. For instance, if a browser allows a user to configure a default payment app for a particular Web site, other payment apps are considered ignored for that site.
* **matching payment app**: an enabled payment app that:
  * has at least one enabled payment method that the merchant accepts.
  * is not an ignored payment app.
* **selected payment app**: a matching payment app selected by the user to make a payment for a given transaction.

# Scope of this document

* This document is limited to discussion of browser-based payment apps. In the text below, the term **payment app** is therefore short-hand for **browser-based payment app**.
* This document does not discuss the computation of "matching payment app".
  * We have discussed separately computing the intersection of merchant-accepted payment methods and user enabled payment methods. The matching algorithm should be defined elsewhere.
* This document does not (yet) discuss merchant-recommended or browser-recommended payment apps.

# Payment App Lifecycle

## Registration and update by the User

* The user must be able to register or update a payment app with a browser.
* During registration and update, a payment app:
  * **must** provide the following information:
    * Supported payment methods
    * Enabled payment methods
  * **may** declare unsupported payment methods

## Unregistration by the User

* The user must be able to unregister a registered payment app (that is, turn it into an unregistered payment app).

# Payment App Selection by the User

* The user agent must display all matching payment apps.
* The user must be able to select any matching payment app.

# Browser Invocation of Selected Payment App

* The browser must invoke a selected payment app.

## Input requirements

## Output requirements

# Browser Handling of Payment App response

# See also

* [Payment apps](https://w3c.github.io/webpayments/proposals/paymentapps/payment-apps.html) unofficial draft by Adrian Hope-Bailie.

