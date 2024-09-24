The Web Payments Working Group is meeting on 23-24 September 2024 as part of [TPAC 2024](https://www.w3.org/2024/09/TPAC/).

Logistics:

* Meeting Room: 4 Concourse Level - Huntington
* Zoom information is available in the calendar entries:
  * [23 September calendar entry](https://www.w3.org/events/meetings/2162efdd-653e-43ab-8b91-6570e1791853/)
  * [23 September calendar entry for Digital Credentials and payments](https://www.w3.org/events/meetings/47b69f98-794f-4aa4-9aa5-b8a9f0c1473e/)
  * [24 September calendar entry](https://www.w3.org/events/meetings/48627a85-c65d-41f8-b513-b172d36abb12/)
  * [25 September calendar entry for joint discussion with WebAuthn WG](https://www.w3.org/events/meetings/ad4b8e60-35ce-4c2c-b52b-df4c92f148ff/)

# Registration

* [Registration](https://www.w3.org/register/tpac2024)
* [Who from the WPWG has registered](https://www.w3.org/register/tpac2024/registrants#meeting-346)
* See also the [WPSIG agenda](https://www.w3.org/securepay/wiki/Meeting/Sep2024)
* Please read the [Antitrust and competition policy - 2024 version](https://www.w3.org/policies/antitrust-2024/) before the meeting
* [More on TPAC 2024](https://www.w3.org/2024/09/TPAC/)

# Agenda

## Monday, 23 September

* 09:00-10:30:
  - (5m) Housekeeping, welcome, dinner plans (NickTR)
  - (45m) [Fraud trends](https://www.w3.org/2024/Talks/TPAC/entersekt-fraud-20240923.pdf) (Gerhard)
  - (30m) [Regulatory trends](https://www.w3.org/2024/Talks/TPAC/fime-worldline-regs.pdf) (Jean-Luc)
* 10:30-11:00: Break
* 11:00-12:30: Passkey deployment experience and SPC
  - (45m) Visa SPC experience (Doug)
  - (45m) Mastercard: WebAuthn experiences and getting to SPC (Jonathan)
* 12:30-14:00: Lunch
* 14:00-15:30: [Chrome updates around SPC](https://www.w3.org/2024/Talks/TPAC/chrome-spc-20240923.pdf) (Stephen / Rouslan)
  - Presentations
    * [SPC device key proposal](https://github.com/w3c/secure-payment-confirmation/issues/271)
    * UX changes and feedback
  - Discussion
    * Other UX requests? 
    * Are we closer to support for roaming authenticators?
    * Any changes to SPC deployments in browsers? 
    * Any updates on native app integration?
    * Nick Steele presentation?
* 15:30-16:00:
  - [Improving address autofill](https://github.com/WICG/address-autofill) (Yoav Weiss, confirmed)
* 16:00-16:30: Break
* 16:30-18:00:
  - [Digital Credentials and Payments](https://docs.google.com/presentation/d/1hCd4xZSsZ_TsyeiVAyrhLk6T7LkCb2OE/edit#slide=id.g3021d8ee486_0_6). See the [Digital Credentials API](https://wicg.github.io/digital-credentials/)
  - In particular from WPWG perspective: how do new APIs relate to PR API and PH API?

* 19:00: Group dinner at Koobikland

## Tuesday, 24 September

* 09:00-09:05: Group photo
* 09:05-10:30:
  - Authentication for Payments in Brazil / Latam (MercadoLibre)
* 10:30-11:00: Break
* 11:00-12:30:
  - [Payment Handlers](https://www.w3.org/2024/Talks/TPAC/chrome-ph-20240924.pdf) (e.g., [review issues](https://github.com/w3c/payment-request/issues/)).
  - Payment Request
  - Confirmed with I18N: Discussion with I18N WG to refresh our memories about [closed issues](https://github.com/w3c/payment-request/pull/955) related to addresses with the publication of a Recommendation. We have since added back addresses in the [7 August 2024 CRD](https://www.w3.org/TR/2024/CRD-payment-request-20240807/). 
* 12:30-14:00: Lunch
* 14:00-16:00:
  - Merchant perspectives (Steve Cole, MAG)
  - Other options for this time frame: overflow, issue review, charter review, ideas for new work
  - Next TPAC: 10-14 November in Kobe, Japan
* 16:00-16:30: Break
* 16:30-18:00:
  - Joint meeting with Web Authentication WG in California A. [Slides for agenda](https://www.w3.org/2024/Talks/TPAC/wpwg-webauthn/)

# Archived

Note: These were candidate agenda items.

* SPC
  * Progress on [device binding in SPC proposal](https://github.com/w3c/secure-payment-confirmation/issues/271)
  * Passkey deployment experience and SPC
    * Presentation by Doug (30m)
    * Mastercard passkeys: WebAuthn experiences and getting to SPC (30m)
  * Chrome implementation updates
  * Feedback on UX changes in Chrome implementation.
  * [Issue](https://github.com/w3c/secure-payment-confirmation/issues) review
* Fraud trends
  * Entersekt presentation (30m presentation, 30m discussion)
* Joint session with Web Authentication (scheduled for Tuesday afternoon 4:30-6pm): 
  * Survey of evolving regulatory requirements related to authentication and payments.
  * How emerging APIs might work together to give 2FA.
  * The FIDO Financial Services Special Interest Group has been working on a set of requirements on passkeys for payments. They previewed a draft of the requirements at the 25 July Web Payment Security IG meeting.
  * Related to that, are there any discussions happening around WebAuthn related to policies (cf. [UAF policies](https://fidoalliance.org/specs/fido-uaf-v1.2-ps-20201020/fido-uaf-protocol-v1.2-ps-20201020.html#policy-dictionary))?
  * There has been some discussion about [new errors codes](https://github.com/w3c/webauthn/wiki/Explainer:-New-Error-Codes-(2024-Edition)) within the WebAuthn WG. The Web Payments WG has had analogous discussions about error codes in SPC. Our goal is to enable different parties to respond appropriately to errors so that users are not confused during a payment experience.
  * The SPK extension was dropped. Are there any other extensions (e.g., UVI and UVM) that the group expects to remove from L3?
  * We would also like to get an update on [Simple Transaction Authorization Extension (txAuthSimple)](https://github.com/w3c/webauthn/issues/2022) and its relevance to SPC.
  * During other parts of the Web Payments WG we are likely to hear some pilot results from using SPC (or Web Authn) during checkouts, and if we have any useful news, we’ll be sure to share it with the WebAuthn WG.
  * We always like to hear “the latest from the WebAuthn WG.” It would be great to spend a few minutes on what the latest discussions are, anticipated changes, and the group’s plans for the next year (until TPAC 2025).
  * Can we have more regular updates and facilitate communication about needs and requirements?
* Merchant perspectives
  * MAG perspectives?
* Payment request and payment handlers (Monday?)
  * Summary of what is back in updated CRs.
  * Possible joint meetings with Privacy and/or I18N groups
  * [Improving address autofill](https://github.com/WICG/proposals/issues/162)
* Authentication / Identity
  * Monday 16:30-18:00: Digital Credentials API (after WICG 2-4pm on Monday, so 16:30-18:00 slot) / WebAuthn /   
  * FedCM update?
* Payment methods
  * Interledger protocol / Web Monetization updates
  * Payments in Brazil (MercadoLibre)
  * Open Banking?
  * Faster payments in South Africa? (Gerhard looking into this.)
  * GooglePay Secure Authentication? (Could not get approval this time; will aim for a future meeting.)
* Charter 
  * Valid through July 2025