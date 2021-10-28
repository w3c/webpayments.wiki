This is the agenda of a WPWG meeting: 29 March - 1 April.

* [Registration](https://www.w3.org/2002/09/wbs/83744/wpwg-remote-2021/). Please register to help us manage attendance. See [attendance](#Attendance) below.
* [28 Oct logistics](http://www.w3.org/2021/10/wpwg-20211028.ics). [Earlier call in logistics](http://www.w3.org/2021/02/wpwg-remote-2021.ics). Requires a W3C Member account.
* Meet on [irc.w3.org](http://irc.w3.org/) in #wpwg

# Background Reading

* [Secure Payment Confirmation (SPC)](https://github.com/rsolomakhin/secure-payment-confirmation)
* [SPC and Open Banking Use Cases](https://docs.google.com/document/d/1qjBPa6l0EM9A3sLl9neccq_8UPHe90jXTGXqcbge2vQ)
* [Stripe presentation](http://www.w3.org/2021/Talks/spc-pilot-202103.pdf)

# Minutes

* [29 March](https://www.w3.org/2021/03/29-wpwg-minutes.html)
* [30 March](https://www.w3.org/2021/03/30-wpwg-minutes.html)
* [31 March](https://www.w3.org/2021/03/31-wpwg-minutes.html)
* [1 April](https://www.w3.org/2021/04/01-wpwg-minutes.html)

# Agenda

**[Please Review Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)**

Times below shown are ET. Other time zone hints: 15h00-17h00 UTC / 8-10am PDT / 4pm-6pm BST.

## 29 March

* 11:00-11:10: Welcome, IRC, [Antitrust reminder](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance) (Nick Telford-Reed)
* 11:10-11:30: Background to the agenda / problem statements ([slides](http://www.w3.org/2021/Talks/ahb-wpwg-20210329.pdf)) (Adrian Hope-Bailie)
* 11:30-12:30: SPC experimental results and discussion (Benjamin Tidor, Stripe)
   * See [18 March presentation](http://www.w3.org/2021/Talks/spc-pilot-202103.pdf) and [summary blog post on SPC](https://www.w3.org/blog/wpwg/2021/03/26/secure-payment-confirmation-stripe-experiment-and-next-steps/)
* 12:30-13:00: EMV&reg; 3DS risk assessment requirements (Sameer Tare, Mastercard)

## 30 March

* 11:00-12:00: SPC and frictionless flows ([slides](http://www.w3.org/2021/Talks/entersekt-20210330.pdf)) (Gerhard Oosthuizen, Entersekt)
* 12:00-12:45: [SPC and open banking](https://docs.google.com/document/d/1qjBPa6l0EM9A3sLl9neccq_8UPHe90jXTGXqcbge2vQ) ([slides]( https://docs.google.com/presentation/d/1xvuO67_YzkGfavNKY-tEgRVCDp9PMIyksQF5p225JMI/edit?usp=sharing))(Chris Wood)

## 31 March

* 11:00-12:15: SPC design considerations and initial API thoughts ([slides](http://www.w3.org/2021/Talks/spc-design-20210331.pdf))(Danyao Wang, Google)
  * 30 mins: Scope and parameters of the design space
  * 10 mins: Crowdsource interest and priority for the use cases
  * 30 mins: Open Discussion
  * Next steps / call for editors for a task force
* 12:15-12:40: Worldline demo (Anne Pouillard, Worldline)
* 12:40-13:00: [Second Google origin trial for SPC](https://developer.chrome.com/origintrials/#/view_trial/2735936773627576321)

## 1 April

* 11:00-12:00: SRC use cases and requirements ([slides](http://www.w3.org/2021/Talks/spc-src-20210401.pdf)) (Jonathan Grossar, Mastercard) 
* 12:00-12:30: Discussion with Web Authentication WG (WebAuthn Chairs)
  * Level 2 status, Level 3 plans, any new payments features needed?
* 12:30-13:00: 
  * Next meeting: [15 April (agenda)](https://github.com/w3c/webpayments/wiki/Agenda-20210415)
  * SPC next steps: start task force, set up (new) repo
  * PR API Next Steps update
  * Overflow and wrap-up

## Postponed:

* Chrome research on browser changes related to privacy / payments (Google)


# Requirements

This is a list of comments overheard during the meeting that may help us identify future requirements related to SPC.

* Is the core of SPC the transaction confirmation dialog
* Make the enrollment flow a standardized part of SPC.
* Localization requirements of browser-standard displays
* Nature of SPC Credentials and relation to Web Authentication Credentials:
   * RP should be able to upgrade a WebAuthn credential to an SPC credential (SPC as "drop-in" solution)
   * Parties should be able to distinguish the type of credential for a credential id (namely: standard Web Authn v. SPC Credential)
* UX behavior: if you don't have an authenticator, need silent fail to allow for seamless fallback.
* Allow flexibility for no user presence check
  * See Entersekt proposal as starting point
* SPC should be usable in delegated authentication scenario (delegation to the merchant)
* Should SPC be tightly coupled to WebAuthn, or could it be used with other authentication techniques?
* Should be possible to do SPC enrollment outside payment flow
* Allow transaction to be completed (with initial ID&V) while SPC enrollment is happening.
* Should be able to call SPC from an iframe?
* Should be able to call SPC from a payment handler?
* Should roaming authenticators be included in SPC's scope? 
* Open banking:
   * What is value proposition to ASPSPs?
   * Does extending the SPC draft to add the consent identifer as a challenge make sense?
   * Is the name "Web Payments Cryptogram" too card-specific? Proposed: Payment Authorization Assertion
   * How does the PISP get access to the public key for assertion verification? (Ian: Might be done out-of-band)
* SRC:
   * SRCi/DCF can invoke FIDO, even as a non-RP origin, and retrieve FIDO assertion.
   * SCRi/DCF has a mechanism to understand whether browser supports SPC
   * SPC can be used with multiple payment methods
   * SPC credential includes card metadata from relying party
   * Transaction confirmation dialog displays card metadata, merchant origin, transaction amount.
   * No requirement to have a FIDO challenge generated by the RP, as long as the party that generates it is an entity trusted within the SRC system.
   * FIDO assertion data includes merchant identifier and transaction amount in the signature.
   * To explore: How keys are exchanged between RPs (e.g., merchant) with SRC system (for validation)
   * Can SPC Credential be used to recognize a user returning to the same browser? E.g., authorized origin queries the browser in a payment context to retrieve all or part of SPC credentials stored for that origin or payment method.
* What level of flexibility is required for nonce generation? Are there use cases where browser-generated challenges would be useful?
* Use Large Blob to create portable stored data to reduce enrollment costs (cf. John Bradley)
* We heard an idea for an opaque identifier to represent a payment credential as stored in the browser (or in Large Blob). The browser would know how to map the opaque identifier to metadata associated with the payment credential, such as art, credential id, and rpid. Enrollment would involve associating the opaque identifier with the payment instrument (on the RP server). It is likely that the opaque identifiers would (like credential ids) be origin-bound. (Note that such ids could be returned to merchants and would be privacy protecting, but they would lack routing information; is such routing information required in practice?)

See also: [SPC issues list](https://github.com/rsolomakhin/secure-payment-confirmation/issues)

# SPC Task Force Volunteers

The following people have expressed interest in participating in an SPC task force:

* Benjamin Tidor (Stripe)
* Rolf Lindemann (Nok Nok Labs)
* Gerhard  Oosthuizen (Entersekt)
* Adrian Hope-Bailie (Coil)
* Marcos Caceres (W3C)
* Stephen McGruer (Google)
* Michel Weksler (Airbnb)
* Sameer Tare (Mastercard)
* Chris Wood

# Attendance

* [Who has registered](https://www.w3.org/2002/09/wbs/83744/wpwg-remote-2021/results)
* Bastien Latge (EMVCo)
* Christina Hulka (FIDO)
* Sameer Tare (Mastercard)
* Richard Ledain (EMVCo)
* Christian Aabye (Visa)
* James Longstaff (Deutsche Bank)
* Jean-Luc di Manno (FIME)
* Gustavo Kok (Netflix)
* Rafael Cappelletti (Klarna)
* Ulf Leopold (Klarna)
* Daniele Berto (Klarna)
* Remo Fiorentino (Klarna)
* Timo Gmell (Klarna)
* Aleksei Akimov (Adyen)
* Antoine Cathelin (Adyen)
* Deepu K Sasidharan (Adyen)
* Eric Alvarez (Adyen)
* Lucas Bledsoe (Adyen)
* Marc Perez i Ribas (Adyen)
* Nils Brenkman (Adyen)
* Staci Shatsoff (US Federal Reserve Bank of Boston)
* Vish Shastry (PayPal)
* Gargi Sharma (PayPal)
* Ryan Regan (PayPal)
* Jayasaleen Shanmugam (PayPal)
* Kincaid O'Neil (Coil)
