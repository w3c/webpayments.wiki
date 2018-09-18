This wiki is for discussion purposes and does not represent consensus. Questions? Contact the Web Payments Working Group (public-payments-wg@w3.org).

# Background

[WebAuthn](https://www.w3.org/TR/webauthn/) and other FIDO2 specifications collectively enable users to authenticate easily to online services with desktop or mobile devices with phishing-resistant security.
The protocol offers strong security properties in conjunction with streamlined, multifactor authentication. Single-gesture multi-factor authentication promises to enable streamlined and secure payments.

Web Authentication involves an enrollment operation, and some parties have indicated concerns about the user experience friction that would add to some types of transactions. 

To further reduce friction, EMVCo's 3D Secure 2 specification involves a two-step process:
 
* JavaScript is injected into a merchant site to create a device fingerprint that issuing banks use as input to risk analysis. 
* The issuing bank can tell the merchant that the risk is low, and the merchant will likely have the payment
authorized without further user interactions. 
* Or, the issuing bank can request a "step up", essentially an explicit user authentication to gather additional information for risk analysis.

From a browser perspective, JavaScript for device fingerprinting is an anti-pattern because doing so breaches privacy in non-transparent ways and browsers are constantly looking for ways to protect user privacy.

Rather than continue the status quo of an arms race between browsers and payment handlers, the following is an attempt to establish a framework that works for both parties. It should be recognized that financial institutions frequently feed the "signals" from browsers into black-box machine learning algorithms (often operated by third parties, e.g., FireEye). There is no one signal that indicates risk and the resulting risk scores are constantly changing in real-time based on real-world conditions. Thus, a risk score cannot be performed by a browser and a browser can only serve to provide the signals back to the algorithms that have a more global perspective.


