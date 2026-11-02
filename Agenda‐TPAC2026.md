The Web Payments Working Group meets 09:00-16:45 UTC on 29 October as part of [TPAC 2026](https://www.w3.org/news-events/tpac/2026/). 

# Minutes

* [29 October 2026](https://www.w3.org/2026/10/29-wpwg-minutes.html)

# Registration

* [Who has registered](https://www.w3.org/register/tpac2026/registrants#meeting-463) (requires a Member account).
* [Calendar entry](https://www.w3.org/events/meetings/ac42cfe0-e46f-4fae-b778-850da97c4e74/)
* See also the [WPSIG agenda during TPAC](https://github.com/w3c/wpsig/wiki/TPAC-2026-face%E2%80%90to%E2%80%90face-meeting-(26%E2%80%9027-October)) (26-27 October)

# Participation policies

* [W3C Code of Conduct](https://www.w3.org/policies/code-of-conduct/)
* [Antitrust and competition policy](https://www.w3.org/policies/antitrust-2024/)

# Meeting goals

* Share updates on adoption and implementation progress, especially around SPC and PR/PH API.
* Calibrate expectations about the future of current deliverables and identify opportunities for the next Working Group charter (e.g., around agentic payments).

# Agenda

[Join IRC](https://webirc.w3.org/) in the channel #wpwg

## Welcome

* 09:00-09:10: Welcome, participation policies, meeting goals, show of hands for dinner. (Nick Telford-Reed)

## Secure Payment Confirmation (SPC)

* 09:10-10:00: Pilot updates and views on the future of SPC (Visa, Mastercard)
  * Pilots / adoption updates? Any obstacles?
  * Low friction flows (passkeys optional SPC parameter)
  * Emerging regulatory requirements that have an impact on SPC
  * Chrome implementation updates or plans? Adoption info?
* 10:00-10:30: SEB perspectives on SPC (Magnus Hanno, SEB) ([Magnus Hanno slides](https://www.w3.org/2026/Talks/TPAC/hanno-seb-spc-tpac2026.pdf))
* 10:30-11:00: Break
   * Ian to solidify dinner numbers with the restaurant.
* 11:00-11:30: Increasing support for non-platform authenticators (Darwin Yang, Google) ([Darwin slides](https://www.w3.org/2026/Talks/TPAC/chrome-nonqueryable-tpac2026.pdf))
 
## Wallets and agentic

* 11:30-12:00: Device Bound Session Credentials update (Confirmed Artiom Casapu and Lucas Santos) ([DBSC slides](https://www.w3.org/2026/Talks/TPAC/dbsc-tpac-2026/))
* 12:00-12:45: Payment Request and digital credentials (brainstorming, grounded in TPAC 2025, Sami Tikkala) ([Sami slides](https://www.w3.org/2026/Talks/TPAC/emvco-dpc-prapi-tpac2026.pdf))
* 12:45-13:45: Lunch

## Open discussion

* 13:45-14:15: Where we need improvements for agentic payments (Cathy Li, Meta)
* 14:15-14:30: Updates from Chrome Team on SPC (deployment, feature enhancements) ([Stephen McGruer slides](https://www.w3.org/2026/Talks/TPAC/chrome-spc-updates-tpac2026.pdf))
* 14:30-14:45: Recap of SPC next steps
  * Discuss Visa/Mastercard capability requests
  * Discuss SEB / roaming authenticator request
* 14:45-15:00: Open discussion - Where are we in the WG vision for payments on the Web?
  * Are there new use cases for our existing APIs?
     * See, for example [TPAC 2025 MVP list of features/use cases](https://www.w3.org/2025/12/04-wpwg-minutes#spc-mvp)
* 15:00-15:30: Break

## Payment handlers

* 15:30-16:00: Experimental support for Payment Request and Payment Handlers (Dustin Jones, PayPal)
* 16:00-16:15: Chrome implementation updates on payment handlers ([Stephen McGruer slides](https://www.w3.org/2026/Talks/TPAC/chrome-ph-updates-tpac2026.pdf))
* 16:15-16:45: Issues
    * Provide more modal window control to handler (PayPal, Shopify)
    https://github.com/w3c/payment-request/issues/1075
    * Discussion of structured payment handler errors
    https://github.com/w3c/payment-request/issues/1076
    * Nested payment handlers
    https://github.com/w3c/payment-request/issues/1077
    * [Service worker-less web based payment handlers](https://github.com/w3c/web-based-payment-handler/issues/433)
* Break / Next up at TPAC
    * [Breakout sessions after the break](https://www.w3.org/calendar/tpac2026/breakout-sessions/grid/#d20261029)
* 19:00 dinner at the [Canal Bank Cafe](https://www.canalbankcafe.ie/)