The Web Payments Working Group is meeting on 10-11 November as part of [TPAC 2025](https://www.w3.org/2025/11/TPAC/). See also the [WPSIG agenda](https://www.w3.org/securepay/wiki/Meeting/Nov2025) during TPAC.

# Calendar info

Calendar entries include Zoom information.

* [Monday](https://www.w3.org/events/meetings/145277e4-38e8-4454-b065-836171473b42/)
* [Tuesday](https://www.w3.org/events/meetings/23cc79d9-d1d2-4cab-9f54-2b3d7bc13633/)
* [Tuesday joint meeting with WebAuthn](https://www.w3.org/events/meetings/ca2eef4b-fe56-4339-b194-d035a7070a60/)

# Policies

* [W3C Code of Conduct](https://www.w3.org/policies/code-of-conduct/)
* [Antitrust and competition policy](https://www.w3.org/policies/antitrust-2024/)


# Agenda

## Monday, 10 November 2025

* 09:00-09:30: [Welcome, intros, admin, state of the group, goals, dinner](https://docs.google.com/presentation/d/11e3agvUiK1r8Z1_yhL1XSt44kTHZBQz_pfyS1flJZWU/edit?usp=sharing)
* 09:30-10:30: SPC experimentation findings
  * Visa, Mastercard, Stripe
* 10:30-11:00: Break
  * Show of hands for dinner
* 11:00-12:30: 
  * SPC implementation updates and [authenticator discussion](https://lists.w3.org/Archives/Public/public-payments-wg/2025Aug/0000.html)
    * Double step-up situation? (see [issue 287](https://github.com/w3c/secure-payment-confirmation/issues/287) and [issue 315](https://github.com/w3c/secure-payment-confirmation/issues/315))
    * Desktop
    * Other operating systems
* 12:30-13:45: Lunch
* 13:45-15:00: SPC use cases and issues
    * Topic came up of dropping passkeys from SPC. Discussion.
    * [Support for multiple RPs in the Payment Request API for SPC](https://github.com/w3c/secure-payment-confirmation/issues/310)
    * Can SPC be designed to grow to accommodate more use cases more easily? Examples:
       * Agentic
       * [Proposal: Extending Payment Confirmation experience to include line items](https://github.com/w3c/secure-payment-confirmation/issues/313)
       * Recurring (see [issue 185](https://github.com/w3c/secure-payment-confirmation/issues/185#issuecomment-3372062838))
       * This might also help as people think about SPC in light of emerging wallets and digital payment credentials (see [wallet comparison](https://github.com/w3c/webpayments/blob/gh-pages/wallet-tech.md))?
       * SPC without passkeys (BBKs alone) for single-factor authentication / registrationless authentication / SMS replacement
       * [SPC with cards as authenticators](https://github.com/w3c/secure-payment-confirmation/issues/276)
    * In general, how to encourage more experimentation of new ideas?
* 15:00-15:30: Break
* 15:30-16:00: SPC use cases and issues (continued)
    * [Should SPC be limited to passkeys with the payment bit set?](https://github.com/w3c/secure-payment-confirmation/issues/299)
    * [Other issue review](https://github.com/w3c/secure-payment-confirmation/issues)
* 16:00-16:45: Priorities, activities, longer term plans
* 19:00: Dinner at "Shukei En" restaurant on 29th floor of the Portopia Hotel


Followed by breakout sessions.

The Chairs anticipate a group dinner on Monday.

## Tuesday, 11 November 2025

There will be breakout sessions before the group meeting starts

* 09:45-11:00: Digital wallets
  * [Facilitated payment links](https://wicg.github.io/paymentlink/) (see [comparison of wallet technologies](https://github.com/w3c/webpayments/blob/gh-pages/wallet-tech.md))
    * [TAG review issue 1015](https://github.com/w3ctag/design-reviews/issues/1015). (Are TAG members available for this discussion?)
    * Relation to payment handlers and DC API wallets
    * Ask for show of hands whether to take this up (see [call for consensus thread with limited support](https://lists.w3.org/Archives/Public/public-payments-wg/2025Nov/0000.html))
  * Payment request / payment handler
    * [Improved error codes in Payment Request](https://github.com/w3c/payment-request/issues/1040)
    * Any implementation updates?
    * Any adoption update?
    * Any real-world demand for SPC in a payment handler?
    * Are any changes needed to support agentic payment scenarios?
    * Relation to DC API wallets?
  * Other topics
    * See also Thursday trust signals discussion.
* 11:00-11:30: Break
* 11:30-13:00: Payments in Japan
  * Japan governmental agencies on phishing-resistant MFA (Morimori for 15-20 minutes)
  * Survey of state of Japan payment industry, the status of interbank networks, and CBDCs (Takashi Minamii/JCB for 30 minutes)
  * Rakuten perspectives on ecommerce in Japan (Julien Cayzac / Rogerio Matsui) (30 minutes)
* 13:00-14:15: Lunch
* 14:15-15:00: Authentication and Payments
  * SPC issues to address in MVP
  * DBSC update (Daniel Rubery)
    * Authentication and payments (see also DBSC and [WebBotAuth](https://datatracker.ietf.org/wg/webbotauth/about/) and [HTTP SIG](https://oauth.net/http-signatures/))
* 15:00-16:00 Joint meeting with Web Authentication WG
  * FIDO requirements for payments (Jean-Luc di Manno, 15 mins)
  * SPC and immediate mediation (Tim Cappalli, 20 mins with discussion)
  * Passkeys and Agentic AI (Fahad Saleem, 15 mins with discussion)
* 16:00-16:30: Break
* 16:30-18:00: Joint meeting with Web Authentication WG
  * [Ian's slides with agenda](https://docs.google.com/presentation/d/1Iw0KuNtwp8Hqw1O2PSmaXDj_6IYt3AT4YMlLcXjTOGI/edit?slide=id.p#slide=id.p)
  * Updates from WPWG to WebAuthn
     * Short update on browser-bound key (BBK) enhancement to SPC (Ian? Stephen?)
  * SPC issues where WPWG would like WebAuthn input
     * [Multiple RPs](https://github.com/w3c/secure-payment-confirmation/issues/310)
     * [Other SPC issues related to WebAuthn](https://github.com/w3c/secure-payment-confirmation/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22WebAuthn%20liaison%22) (Ian)
  * Questions from WPWG to WebAuthn
    * Status of [immediate mediation](https://github.com/w3c/webauthn/issues/2228) (related to fallback UX)?
    * [Passkey endpoints / existing WebAuthn well-known URL](https://www.w3.org/TR/passkey-endpoints-1/)
      * Could this be used to reach out to RP during SPC call (cf. [issue 287](https://github.com/w3c/secure-payment-confirmation/issues/287))?
    * Update on WebAuth L3 and L4 plans
      * Input from WPWG to WebAuthn discussion of L4 requirements

# Registration

* [Registration](https://www.w3.org/register/tpac2025)
* [Who has registered](https://www.w3.org/register/tpac2025/registrants#meeting-439)

# Notes from discussion

* Key questions: 
   * Resolve SPC relationship with passkeys
   * Prioritize MVP features beyond BBK.
* Relationship between SPC project (immediate benefit) and digital payment credentials (more comprehensive architecture, longer term target)
* Can SPC leverage existing credentials that might be on a device (e.g., in a wallet)?
* Make UX guidance more prominent (via pull request)
   * Do we need more support for dark mode?