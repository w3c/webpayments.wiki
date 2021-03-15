More information about [Secure Payment Confirmation](https://github.com/rsolomakhin/secure-payment-confirmation). The current list of benefits is inspired by and borrows from that document.

# Benefits

## Users

* Improve security and lower friction during online payment, and in particular during guest checkout.
* Increase confidence with biometric payment confirmation in trusted UI. 
   * HOW: Transaction confirmation dialog.

## Payments ecosystem

* Introduce a new FIDO-based authentication value (AV) format, allowing AVs to be generated in secure hardware on the user's device and routed directly on the authorization network. 
   * HOW: Sign transaction data using FIDO authenticator.

* Improve user privacy while still providing tools for payment industry risk assessment.
   * HOW: Cryptographically strong possession signal sent with user consent.

* Aid in satisfying regulatory requirements related to transaction confirmation (e.g., PSD2 dynamic linking).
   * HOW: Transaction confirmation dialog / signing of data.  

## Merchants

* Provide a reliable, reliably low-friction payment authentication mechanism.
   * Browser-native authentication optimized for payment (expected to improve on other authentication approaches).
   * Remove the need to redirect the user to another site to authenticate.
   * Remove need for PSP to open user-facing UX to authenticate the user.
      * HOW: Transaction confirmation dialog (built into browser)

* Improve security boundary between the merchant and issuing bank, avoiding the need to poke holes in Content Security Policy.
   * HOW: PSP can initiate authentication without code injection; issuer still validates results.

## When used with 3DS specifically (or similar flows):

* Reduce latency and increase availability compared to vanilla 3DS.
* Can be used to improve conversion compared to vanilla 3D Secure.
   * HOW: Fewer user gestures required; harmonized experience across sites.

## Benefits of FIDO

Accelerate adoption of FIDO (Web Authentication) to enable two-factor, biometric-enabled, hardware-backed, phishing-resistant checkout. For more on the usability, security, and privacy benefits of FIDO authentication to Web payments, see:

* [What is FIDO?](https://fidoalliance.org/what-is-fido/)
* [FIDO privacy principles](https://fidoalliance.org/fido-authentication/privacy-principles/)
* [FIDO and GDPR](https://fidoalliance.org/white-paper-fido-authentication-and-the-general-data-protection-regulation/)

# To Be Discussed

* Support for low friction (e.g., multifactor) and zero friction flows with the same API, where the preferred friction would be chosen by the RP with input from the merchant. However, user preference (e.g., for explicit interaction) would override other preferences.
* Instrument storage; for more information see [payments architecture notes](https://github.com/w3c/webpayments/blob/gh-pages/proposals/arch2020.md)