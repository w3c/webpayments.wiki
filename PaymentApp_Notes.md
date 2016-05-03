Status: Notes initiated by Ian Jacobs. Edits by WG participants welcome, as well as comments by anyone to public-payments-wg@w3.org. These notes are for discussion and do not represent the consensus of the Web Payments Working Group. 

I have included links to relevant group issues in the text. The document overall relates to [issue 12](https://github.com/w3c/browser-payment-api/issues/12).

# Purpose of this Document

* The Web Payments Working Group is defining a suite of technologies to make payments on the Web. The suite will include the ability for users to register payment apps that they may use during checkout.
* This document is part of an ongoing discussion within the Working Group about how the user registers payment apps, how the browser offers those apps to the user during checkout, how the user selects one to pay, how communications take place between payment app and browser, and so on.
* One reason for the document was to prompt discussion about different methods for invoking payment apps.

# Definitions

## Payment App Source Technology

* **browser-based payment app**: a (browser-based) payment app that runs in a browser. **Note:** In the body of this document **payment app** is used as a short-hand for **browser-based payment app**.

The following definitions are provided for comparison but are not used in this document:

* **Web technology-based payment app**: either a browser-based payment app or a payment app that runs in a Web-based operating system (e.g., FirefoxOS).
* **native payment app**: a payment app built with the operating system default technology stack that uses non-Web technologies. See [issue 50](https://github.com/w3c/browser-payment-api/issues/50).
* **hybrid payment app**: a native payment app that is developed partly with client-side Web technologies.

## Payment Method Support

* **supported payment method**: a payment method the user can configure the payment app to support.
* **enabled payment method**: a payment method the user has configured the payment app to support.
* **unsupported payment method**: a payment method the user cannot configure the payment app to support.

## Payment App Status

* **registered payment app**: a payment app that the user has successfully registered with the browser.
* **unregistered payment app**: a payment app that is unknown to the browser, either because it has never been registered, or it has been unregistered.
* **enabled payment app**: a registered payment app with at least one enabled payment method.
* **ignored payment app**: a payment app that, per user configuration, the user agent does not display as matching and does not invoke for payment. A payment app may be ignored for some transactions and not ignored for others. For instance, if a browser allows a user to configure a default payment app for a particular Web site, other payment apps are considered ignored for that site.
* **matching payment app**: an enabled payment app that:
  * has at least one enabled payment method that the payee accepts.
  * is not an ignored payment app.
* **recommended payment app**: an unregistered payment app recommended by the payee or browser. See [issue 155](https://github.com/w3c/browser-payment-api/issues/155).
* **displayed payment app**: a matching or recommended payment app displayed by the browser for user selection.
* **selected payment app**: a displayed payment app selected by the user to make a payment for a given transaction.
* **invoked payment app**: a selected payment app that has been run by the browser.

## Payment Data

* **paymentRequest API input**: Data provided by the payee's Web application to the browser via the paymentRequest API. 
* **paymentRequest API response**: Data provided to the payee's Web application by the browser after completion of the paymentRequest API.
* **payment app input**: Data provided to the invoked payment app by the browser. This data **may** be a subset of the paymentRequest API input. See [issue 157](https://github.com/w3c/browser-payment-api/issues/157).
* **payment app response**: Data provided by the invoked payment app to the browser after user interaction.

### Note on data

Data is likely to include (some optionally):

* Transaction-specific information (e.g., amount, currency, etc.)
* Payment method information (e.g., supported or unsupported payment methods)
* Input and output data specific to a selected payment method
* Instructions from the payee (e.g., capture shipping address, where payment method data is optional whether it is mandatory for a given transaction; see [issue 97](https://github.com/w3c/browser-payment-api/issues/97)).

# Scope of this document

* This document is limited to discussion of browser-based payment apps.
  * See [issue 39](https://github.com/w3c/browser-payment-api/issues/39).
* This document assumes that the browser is fulfilling the role of [mediator](https://github.com/w3c/webpayments/wiki/Components#payment-mediator). If the mediator is distinct from the browser, it will be necessary to describe their communications.
* This document does not discuss the computation that determines a "matching payment app".
  * We have discussed separately computing the intersection of payee-accepted payment methods and user enabled payment methods. The matching algorithm should be defined elsewhere.
  * See [issue 110](https://github.com/w3c/webpayments/issues/110).
* This document does not (yet) discuss how a payment app communicates registration information to the browser (e.g., via a manifest or some other mechanism).
* This document does not (yet) include registration information requirements related to payment app display (e.g., for branding).
* This document assumes the user may select a single displayed payment app for payment. (The editor urges the Working Group to postpone multi-tender payments to a future version of the API, along with coupons, loyalty points, etc.)
* This document does not (yet) discuss how the paymentRequest API input is converted to the payment app input, or how the payment app response is converted to the paymentRequest API response. The description below should still be relevant whether or not conversion is required.
  * See [issue 146](https://github.com/w3c/browser-payment-api/issues/146), [issue 154](https://github.com/w3c/browser-payment-api/issues/154), [issue 157](https://github.com/w3c/browser-payment-api/issues/157).
* This document does not (yet) discuss handling of exceptions after payment app invocation (e.g., user cancellation of a transaction from within a payment app, authorization failure, or other scenarios).
  * See [issue 128](https://github.com/w3c/webpayments/issues/128)
* This document does not focus on issues of security, privacy, accessibility, or internationalization, all appropriate in future specifications.

# Payment App Lifecycle

## Registration and Update by the User

* The user must be able to register or update a payment app with a browser.
  * See [issue 111](https://github.com/w3c/webpayments/issues/111).
* During registration and update, a payment app:
  * **must** provide the following information:
    * Supported payment methods
    * Enabled payment methods
    * [Invocation information](#browser-invocation-of-selected-payment-app)
  * **may** declare unsupported payment methods
* During registration, a user agent 
 * **should** maintain payment app origin information. This can be used later to improve the display of a payment app associated with the origin of the payee's Web application.

## Unregistration by the User

* The user must be able to unregister a registered payment app (that is, turn it into an unregistered payment app).

# Payment App Display by the Browser

Note: In general, W3C does not define display requirements. In the case of payments, by moving payment app selection to the client-side, we create some new requirements derived from some merchant contractual obligations. Therefore, we anticipate some form of display requirements, but we still do not want to overspecify browser behavior.

When the browser displays payment apps for selection by the user during a transaction:

* The user agent must display all matching payment apps.
* The user agent may display recommended payment apps.
* The browser must distinguish for the user matching payment apps from recommended payment apps.
* The browser should display any payee-recommended apps in the order specified by the payee.
* The user agent may allow the user to configure the display of matching payment apps 
  * Example: The user agent might allow the user to display a preferred payment app "at the top of the list."
  * Example: The user agent might allow the user to set a default payment app for a Web site and only display that payment app (until configured otherwise).
  * Example: the user agent might allow the user to affect the display of a payment app associated with the payee's Web application, for example by listing it "at the top of the list." See [issue 112](https://github.com/w3c/webpayments/issues/112).

## Payment Details Display by the Browser

* If the browser displays payment details, it should do so in the order specified by the payee.

# Payment App Selection by the User

* The user must be able to select any displayed payment app.
* Selection of a recommended (but unregistered) payment app should lead to payment app registration before invocation.

# Payment App Invocation by the Browser

* The browser must invoke a selected payment app with payment app input data.

## Invocation approaches

### JavaScript encapsulation ##

* This approach (explored in the WebRTC specification) involves providing the browser with some JavaScript at registration time. Invoking the payment app means executing the JavaScript with payment app input data. The JavaScript may do any number of things, including HTTP calls to a server or client-side operations.
* Advantages:
  * Flexible, as it does not require agreement on a single HTTP interface, which may make it easier to connect to existing systems. It also allows the payment app provider to manage client and server communications as they prefer.
  * Capable of adhering to the Web security model (same-origin)
* Disadvantages:
  * A fairly new approach for interaction with Web applications

### HTTP ##

* This approach involves providing the browser with a URL to an HTTP server at registration time. Invoking the payment app means using HTTP POST to send it payment app input data.
* Advantages:
  * Familiar Web technology
  * It is conceivable that defining communication with payment apps via HTTP will fulfill the part of the WG charter that talks about HTTP-initiated payments.
* Disadvantages:
  * Less flexible than the other approach because it always requires HTTP support.

# Payment App Response Handling

* The browser must provide the paymentRequest API response to the payee's Web application.

## Response approaches

### JavaScript encapsulation ##

* At some point (after authorized payment, cancellation, or other scenarios) a promise associated with the invocation of the payment app resolves.
* The browser converts the payment app response to the paymentRequest API response.
* The promise associated with the invocation of the paymentRequest API resolves with the paymentRequest API response.

### HTTP ##

* The browser receives the payment app response via HTTP.
* The browser converts the payment app response to the paymentRequest API response.
* The promise associated with the invocation of the paymentRequest API resolves with the paymentRequest API response.
* Advantages:
  * (AdrianHB) The payment app can tailor its response entirely using content-type negotiation and/or redirects. In one instance it may possibly not even render UI. 
  * (AdrianHB) If the user has setup rules in the payment app to automatically authorize certain payments (e.g., from certain merchants below certain values etc) the payment app could simply respond with a JSON-encoded payment response and the browser would never need to render any payment app UI. 
  * (AdrianHB) It supports the case where the payment app wants to redirect the request to native app. This can easily be supported by doing a redirect to a URL with a custom URL protocol.

# Data Collection

There are multiple entities that might collect data from the user during a transaction. Here are some considerations for when an entity might be the right choice to collect data.

* Collect in Web app when:
  * The data relates exclusively to the user's ongoing relationship with payee outside of this transaction.
  * The data is required independent of selected payment method and the browser/mediator does not support its capture.
  * The data affect the e-Commerce flow prior to payment.
  * The data could influence the choice of payment app.
  * The data is specific to this transaction and independent of payment method (e.g., discount code).
  * The Web Payments Working Group charter explicitly puts that data out of scope for the payment APIs.
* Collect in browser/mediator when:
  * The data could influence the choice of payment app.
  * The data is common to many payment methods and across many payees.
  * The data affects the total price (e.g., shipping address, discount code).
  * The data can be widely reused across payees and payment methods (e.g., shipping address).
  * The data is specific to this transaction and independent of payment method (e.g., discount code).
* Collect in Payment App when:
  * The data is very specific to a given payment method.
  * The data relates to the user's ongoing relationship with the distributor of the Payment App. Note: If the payee and the distributor of the Payment App are one and the same, then the Payment App may be a way to refine the user experience for features not yet supported in the mediator/browser. Example: the input payment data could include a callback URL so the Payment App can complete the entire payment processing flow and only return focus to the browser/mediator when it has confirmed the payment.
  * The Web Payments Working Group charter explicitly puts that data out of scope for the payment APIs.

# Payment App Display of Payment Items

* If the payment mediator exposes the displayItems to the user, it MUST expose all of them in the order in which they were supplied.

# Acknowledgments

* Thanks to Zach Koch for the [Payment App Registration Explainer](https://github.com/WICG/paymentrequest/blob/gh-pages/docs/registration.md)
* Thanks to Adrian Hope-Bailie for drafting [Payment apps](https://w3c.github.io/webpayments/proposals/paymentapps/payment-apps.html).
* Thanks to Dominique Hazael-Massieux for discussion of ways to invoke a payment app.
* [Taxonomy of Mobile Application Platforms](http://w3c-webmob.github.io/apps-taxonomy/taxonomy.html)