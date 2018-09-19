To add:
 * encrypt data (after shrinking set) so google server doesn't see data
 * add value proposition to browser maker which is additional security for users (e.g., account validations signals)
 * abstract the server vouching phase; proprietary but possibly chatty

This wiki is for discussion purposes and does not represent consensus. Questions? Contact the Web Payments Working Group (public-payments-wg@w3.org).

# Background

[WebAuthn](https://www.w3.org/TR/webauthn/) and other FIDO2 specifications collectively enable users to authenticate easily to online services with desktop or mobile devices with phishing-resistant security.
The protocol offers strong security properties in conjunction with streamlined, multifactor authentication. Single-gesture multifactor authentication promises to enable streamlined and secure payments.

Web Authentication involves an enrollment operation, and some parties have indicated concerns about the user experience friction that would add to some types of transactions. 

For example, to further reduce friction, EMVCo's 3D Secure 2 specification takes this two-step approach:
 
* JavaScript is injected into a merchant site to create a device fingerprint that issuing banks use as input to risk analysis. The issuing bank can tell the merchant that the risk is low, and the merchant will likely have the payment
authorized without further user interactions. 
* Or, the issuing bank can request a "step up", essentially an explicit user authentication to gather additional information for risk analysis.

From a browser perspective, JavaScript for device fingerprinting is an anti-pattern because doing so breaches privacy in non-transparent ways and browsers are constantly looking for ways to protect user privacy. In addition, in some contexts (such as desktop browsers), an extension can intercept arbitrary JavaScript calls and change their results.

Rather than continue the status quo of an arms race between browsers and payment handlers, the following is an attempt to establish a framework that works for both parties. It should be recognized that financial institutions frequently feed the "signals" from browsers into black-box machine learning algorithms (often operated by third parties, e.g., FireEye). There is no one signal that indicates risk and the resulting risk scores are constantly changing in real-time based on real-world conditions. Thus, a risk score cannot be performed by a browser and a browser can only serve to provide the signals back to the algorithms that have a more global perspective.

In what follows we mostly refer to Web-based payment handlers, although we could broaden the discussion to native apps as well.

# Attack Vectors

* Browsers may be compromised. Therefore we consider how browser makers can play a role in "vouching" for the integrity of a browser as part of increasing confidence in device data returned by a browser API.
* Merchant Web sites may be subject to cross-site scripting attacks, which could tamper with JavaScript from an issuing bank injected as part of a payment flow. Therefore, we consider how an API called in a restricted context (namely payment request event handling within a Web-based payment handler) can reduce XSS attack risk.
* Payment handlers may be bad actors. Therefore, we consider mechanisms such as whitelists to reduce the risk of fraudulent payment handlers.

# Goals

To improve on the status quo of risk engines using JavaScript to get as much data as possible without user consent, it is desirable to do the following:

* Offer higher value or more reliable data to risk engines than what can be achieved today through JavaScript. For example, browsers have information about CPU and GPU but do not make it available through ordinary JavaScript queries.
* Increase confidence in the accuracy of this data by having browsers "vouch" for it (expressed through digital signatures).
* Limit sharing of data to authorized parties.
* Share more or less data with these parties based on browser confidence in those parties.
* Give users the ability to consent to or deny the sharing of this data.

## Incentives

### Users

* Ability to grant explicit consent to share data with trusted parties in exchange for a seamless payment experience.

### Merchants

* Lower friction for users at checkout
* Easier checkout development and maintenance (since no JavaScript injection)
* Better performance (faster page loads)

### Issuing Banks

* High value data not otherwise available through JavaScript
* Browser confidence signals about data accuracy.
* High quality, trusted payment handlers can access more data, increasing their value to customers.

### Browsers

* Provide users with increased security and privacy, and a good user experience. Creating this type of API would be consistent with other efforts to reduce silent access to user data such as [ITP2](https://webkit.org/blog/8311/intelligent-tracking-prevention-2-0/).
* Ability to distinguish themselves in the market by tailoring data they are willing to return to payment handlers based on their own risk analysis.
* Increase trust in Web commerce.

### Card Networks

* Help certify payment handler quality in the ecosystem (e.g., to inform browser risk assessments).
* The data available through this API can be used within a framework such as 3DS2.

# How it Could Work

* For discussion, let's call this browser API the Device Data API. Below we assume it is used by Web-based payment handlers.
* During checkout, the user pushes the "buy" button which invokes Payment Request API. The user selects a 
Web-based payment handler (via Payment Handler API) to make a payment. The payment handler calls the Device Data API and provides a unique identifier for this transaction. We imagine that a payment handler may not want "all the data available, so the payment handler should be able to specify individual fields it wants. Some of those values may not be available to them (see browser maker assessment of payment handlers below). The payment handler also provides a URL where the browser maker's server can fetch a public key; this is used to encrypt the response that goes back to the payment handler.
  * This feature suggests we will need to define a standardized data set. Would that data set change by device type?
* The browser determines whether the payment handler is authorized to call the API. This may be done in a variety of ways, including whitelisting (such as through a payment method manifest). The browser also determines whether the call is made in a valid service worker context.
* If all goes well, the browser collects data (such as that in [fingerprint.cc](https://codesearch.chromium.org/chromium/src/components/autofill/content/browser/risk/fingerprint.cc?q=fingerprint.cc&sq=package:chromium&g=0&l=1)) and sends it in a secure fashion to a server run by the browser maker. The data set is limited to those fields requested by the payment handler. 
* The browser maker's server performs two proprietary operations:
  * A determination of the integrity of the browser. For example, if the user is logged into a Google account, Google can use proprietary approaches to assess risk.
  * A risk analysis of the payment handler that made the call (e.g., via certificates, certification by third parties).
* The browser maker server returns a response to the browser. Because either the browser or the payment handler (or both) may be untrusted, the response is encrypted (using the payment handler's public key) and signed (using the browser maker server's key). This enables the browser maker's server to hide the response from the browser (important if the browser maker's server wishes to inform the payment handler that the browser has been corrupted). It also allows the payment handler to verify that the response came from the trusted server. If the browser maker can return more or less data to the payment handler (including no data) based on the risk assessment of the payment handler. The response also includes the unique identifier originally sent by the payment handler.
* The payment handler decrypts the response data, verifies the server trusts the browser, verifies the response matches the unique identifier sent by the payment handler when the API was called, and feeds it to a risk engine.

# FAQ

# When might this API be of interest compared to WebAuthn?

WebAuthn shows great promise, especially with imminent one-touch multifactor authentication user experiences. However, one can imagine some scenarios where a Device Data API might be of interest:

* If the user prefers less friction (e.g., one less user gesture, no need for hardware) with trusted payment handlers.
* If the user's environment does not yet support WebAuthn, or the user has no compliant hardware.
* As a complement to WebAuthn to gather additional data, with user consent.

# Notes and Questions

* This mechanism requires server calls, but we are assuming the user is online during the e-commerce transaction.
  




