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
* **enabled payment app**: a registered payment app with at least one enabled payment method.
* **matching payment app**: an enabled payment app that matches a merchant-accepted payment method. 

# Scope of this document

* This document is limited to discussion of browser-based payment apps. 
* This document does not discuss how a payment app is determined to be a matching payment app (e.g., after computation of the intersection of the merchant's accepted payment methods and the app's enabled payment methods).

# Payment App Lifecycle

## Registration and update

* During registration and update, a payment app:
  * **must** provide the following information:
    * Supported payment methods
    * Enabled payment methods
  * **may** declare unsupported payment methods
* After registration:
  * The browser is able to present a matching payment app to the user as a payment option.
  * The user is able to update the payment app registration information.
  * The user is able to unregister the payment app.
  * Upon selection of the payment app by the user, the browser will invoke the app and handle the response.

## Unregistration

* The user agent must enable the user to unregister a registered payment app.
* After unregistration:
  * The browser must 
  * The user can update the payment app registration information or unregister the payment app.
  * Upon selection of the payment app by the user, the browser can invoke the app and handle the response.


# Payment App Selection by the user

# Browser Invocation of Selected Payment App

## Input requirements

## Output requirements

# Browser Handling of Payment App response

# See also

* [Payment apps](https://w3c.github.io/webpayments/proposals/paymentapps/payment-apps.html) unofficial draft by Adrian Hope-Bailie.

