The Web Payments Working Group is meeting on 10-11 November as part of [TPAC 2025](https://www.w3.org/2025/11/TPAC/).

# Registration

* [Registration](https://www.w3.org/register/tpac2025)
* [Who has registered](https://www.w3.org/register/tpac2025/registrants#meeting-439)

# Agenda

See also the [WPSIG agenda](https://www.w3.org/securepay/wiki/Meeting/Nov2025) during TPAC.

## Monday, 10 November 2025

Focus on SPC!

* 09:00-09:30: Welcome, intros, admin, state of the group, dinner
* 09:30-10:30: SPC experimentation findings
* 10:30-11:00: Break
* 11:00-12:30: 
  * Possibly more findings from pilots
  * SPC implementation updates and authenticator discussion
* 12:30-13:45: Lunch
* 13:45-15:00: SPC use cases and issues
* 15:00-15:30: Break
* 15:30-16:45: SPC use cases and issues (continued)

Followed by breakout sessions.

The Chairs anticipate a group dinner on Monday.

## Tuesday, 11 November 2025

There will be breakout sessions before the group meeting starts

* 09:45-11:00: Digital wallets
  * [Facilitated payment links](https://wicg.github.io/paymentlink/) (see [comparison of wallet technologies](https://github.com/w3c/webpayments/blob/gh-pages/wallet-tech.md))
    * [TAG review issue 1015](https://github.com/w3ctag/design-reviews/issues/1015). (Are TAG members available for this discussion?)
    * Relation to payment handlers and DC API wallets
  * Payment request / payment handler
    * Implementation updates
    * Anything to do for agentic payments?
    * Relation to DC API wallets?
  * Other topics
    * Do we have advice for proof of identity when an instrument is added to a call? (See also Thursday trust signals discussion.)
* 11:00-11:30: Break
* 11:30-13:00: Payments in Japan
  * Japan governmental agencies on phishing-resistant MFA (Morimori for 15-20 minutes)
  * Survey of state of Japan payment industry, the status of interbank networks, and CBDCs (Takashi Minamii/JCB for 30 minutes)
  * Rakuten perspectives on ecommerce in Japan (Julien Cayzac / Rogerio Matsui) (30 minutes)
* 13:00-14:15: Lunch
* 14:15-15:00: Open discussion. Potential topics:
  * Fraud mitigation; what signals would be useful to merchants?
* 15:00-16:00 Joint meeting with Web Authentication WG (@@This start time to be confirmed by WebAuthn WG)
  * FIDO requirements for payments (Jean-Luc di Manno, 15 mins)
  * Passkeys and VCs (Tim Cappalli, 20 mins with discussion)
  * Passkeys and Agentic AI (Fahad Saleem, 15 mins with discussion)
* 16:00-16:30: Break
* 16:30-18:00: Joint meeting with Web Authentication WG
  * Short update on browser-bound key (BBK) enhancement to SPC (Ian? Stephen?)
  * [SPC issues related to WebAuthn](https://github.com/w3c/secure-payment-confirmation/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22WebAuthn%20liaison%22) (Ian)
  * Status of [immediate mediation](https://github.com/w3c/webauthn/issues/2228) (related to fallback UX)?
  * [Passkey endpoints / existing WebAuthn well-known URL](https://www.w3.org/TR/passkey-endpoints-1/)
     * Could this be used to reach out to RP during SPC call (cf. [issue 287](https://github.com/w3c/secure-payment-confirmation/issues/287))?
  * Update on WebAuth L3 and L4 plans
  * Input from WPWG to WebAuthn discussion of L4 requirements
  * Authentication and payments (see also DBSC and [WebBotAuth](https://datatracker.ietf.org/wg/webbotauth/about/) and [HTTP SIG](https://oauth.net/http-signatures/))

# Candidate agenda items

## Joint discussion with WebAuthn WG on 11 November

* [Issues for joint discussion](https://github.com/w3c/secure-payment-confirmation/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22WebAuthn%20liaison%22)
* [Authenticators and SPC](https://lists.w3.org/Archives/Public/public-payments-wg/2025Aug/0000.html)
* FIDO requirements for payments (and impact on passkey and other technology designs for both digital identity and payments) (Jean-Luc)
  * E.g., EIDAS use cases.
  * See also [previous presentation from TPAC 2024](https://www.w3.org/2024/Talks/TPAC/wpwg-webauthn/)
* [Passkey endpoints / existing WebAuthn well-known URL](https://www.w3.org/TR/passkey-endpoints-1/)
  * Could this be used to reach out to RP during SPC call (cf. [issue 287](https://github.com/w3c/secure-payment-confirmation/issues/287))?
* Questions from the WPWG:
  * Status of [immediate mediation](https://github.com/w3c/webauthn/issues/2228) (related to fallback UX)?
  * Agentic AI and authentication discussions?
  * Latest on Level 3? 
  * Plans for Level 4?
* Passkeys and verifiable credentials
  * See [Tim Cappalli presentation: Passkeys and Verifiable Digital Credentials: Friends or Foes?](https://blog.timcappalli.me/p/preso-idv25/)
* DBSC updates?
* How can passkeys integrate in Agentic AI scenarios?

## SPC

* BBK learnings
  * Experimentation findings (Mastercard)
  * Experimentation findings (Visa)
* SPC implementation updates
  * Double step-up situation? (see [issue 287](https://github.com/w3c/secure-payment-confirmation/issues/287) and [issue 315](https://github.com/w3c/secure-payment-confirmation/issues/315))
  * Desktop
  * Other operating systems
* Authenticators
  * See [Authenticators and SPC](https://github.com/w3c/secure-payment-confirmation/blob/main/authenticators-and-spc.md)
  * Should we add support for roaming authenticators for the specific case where they are plugged in?
* Prioritization of next use cases
  * Agentic
     * [Proposal: Extending Payment Confirmation experience to include line items](https://github.com/w3c/secure-payment-confirmation/issues/313)
  * Recurring (see [issue 185](https://github.com/w3c/secure-payment-confirmation/issues/185#issuecomment-3372062838))
  * Single-factor authentication / registrationless authentication / SMS replacement
  * In general, how to encourage more experimentation of new ideas.
* [Issue review](https://github.com/w3c/secure-payment-confirmation/issues)
* Other updates 
  * 3DS updates (and relation, if any, to SPC)

## Digital wallets

### Facilitated payment links

* Status of taking up [facilitated payment links proposal](https://wicg.github.io/paymentlink/)
* Since WHATWG will be at TPAC, great opportunity to present to them or discuss the proposal.

### Payment Request / Payment handlers

* Any adoption updates?
* Any demand for SPC within a payment handler?
* Any Agentic AI scenarios that could involve payment handlers?

## Payments in Japan

* Japan governmental agencies on phishing-resistant MFA (Morimori for 15-20 minutes)
* Survey of state of Japan payment industry, the status of interbank networks, and CBDCs (Takashi Minamii/JCB for 30 minutes)
  * Potential for SPC in Japan?
* Rakuten perspectives on ecommerce in Japan (Julien Cayzac / Rogerio Matsui (30 minutes)

