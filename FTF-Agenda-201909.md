This is a **draft** agenda for the 16-17 September face-to-face meeting of the Web Payments Working Group during [TPAC 2019](https://www.w3.org/2019/09/TPAC/Overview.html). We will update this page with logistics and agenda information.

# Registration
* [Registration](https://www.w3.org/2019/09/TPAC/registration.html) is open until 6 September. 
* [Who has registered](https://www.w3.org/register/tpac2019/registrants#meeting-77) (Member-only)

# Venue and Accommodations

* [Hilton Fukuoka Sea Hawk]( https://www3.hilton.com/en/hotels/japan/hilton-fukuoka-sea-hawk-FUKHIHI/index.html)
2 Chome-2-3 Jigyōhama
Chūō-ku,
Fukuoka city
Fukuoka prefecture 810-8650
Japan
Tel: +81-92-844-8111
* The venue itself is of course a hotel - more details can be seen in the [TPAC 2019 travel arrangements page](https://www.w3.org/2019/09/TPAC/travel.html)

# Preparation

The Chairs recommend reading the following in advance of the meeting:

* **Please review:** [Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)
* [Current Web Payments WG charter](https://www.w3.org/Payments/WG/charter-201803.html)
* [Draft SRC payment method](https://github.com/w3c/src/wiki) and [issues list](https://github.com/w3c/src/issues)
* [PR API 1.0 and 1.1 feature discussion](https://github.com/w3c/payment-request/wiki)
* [Proposed privacy enhancement](https://github.com/w3c/payment-request/pull/873) and [basic card issue 72](https://github.com/w3c/payment-method-basic-card/issues/72)
* [Web Monetization](https://discourse.wicg.io/t/proposal-web-monetization-a-new-revenue-model-for-the-web/3785) and [interview with Stefan Thomas](https://www.w3.org/blog/2019/09/w3c-interview-coil-on-interledger-protocol-and-web-monetization/)

# Agenda

## 16 September

* 8:30-9:00 Get settled, laptop setup.
* 9:00-9:10 Chair welcome, round-the-table intros, administrativa (e.g., dinner count and [W3C Dev meetup](https://www.w3.org/2019/09/Meetup/)), use of breakouts. (Nick Telford-Reed).
* 9:10-9:30: Review of agenda and goals (Nick Telford-Reed)
  * Status of current work (PR API, PH API, SRC, pain points)
  * Candidate future work (rechartering, Web Monetization, pain points)
  * Relationship to other work (WebAuthn, Payments in Asia)
  * Objectives
* 9:30-09:45: [Payment Request API 1.0](https://www.w3.org/2019/Talks/ij-prapi-201909/#start) (Rouslan Solomakhin, Google; Justin Toupin, Google)
  * Chrome demo: retry 
* 09:45-10:30: Payment handlers - where are we, where do we go next? How do we get breakthrough here? 
  * Chrome demos of (1) paymentmethodchange event (2) new UI (3) [337](https://github.com/w3c/payment-handler/issues/337): delegation of requests for data
  * Topic: how to demonstrate value proposition of payment handlers (e.g., conversions, improved security).
  * Topic: standardization of just-in-time install and skip-the-sheet
* 10:30-11:00: Coffee break
* 11:00-13:00: Card Payment Security Task Force
  * SRC briefing - card scheme members of the group reflect on SRC v1 and how it fits with the work of WPWG?   (volunteers needed!)
  * Demos (and how different from April demos). (Jonathan Grossar, Mastercard). Focus on user flows and identity (30 minutes).
  * [SRC payment method draft](https://github.com/w3c/src/wiki) (30 minutes) (Tomasz Blachowitz, Mastercard).
  * On taking up SRC as a Rec-track deliverable (Ian Jacobs)
  * Related topics:
     * Identity/Authentication: WebAuthn from iframe, delegation of authentication, cacheing of authentication results
     * Payment handler experience: [delegation of data request](https://github.com/w3c/payment-handler/issues/337), [browser default handlers](https://www.w3.org/blog/wpwg/2019/05/16/the-next-innovation-in-payment-handler-distribution/), instruments in the sheet.
* 13:00-14:00 Lunch
* 14:00-15:00 Payments in Asia
  * QR Code Payments in Japan (Takashi Minimii, JCB)
  * Updates on Payments in Asia (Sakiko Suzuki, SWIFT Asia)
  * (Demo) GPI Tracked Payment and PR API (Vincent Kuntz, ISO 20022 RA)
* 15:00-15:30 Coffee
* 15:30-16:00 Airbnb experience with Payment Request (Alex Liu, Michel Weksler)
* 16:00-17:45 Breakout session 1
  * Candidate: Merchant and User Adoption
  * Candidate: Payment handlers. Do we need a separate ftf meeting of browser vendors on this topic?
* 17:45-18:00: Recap of breakouts
* 18:00: Note start time tomorrow!
* 18:15: Leave for dinner 
* 19:00: Dinner at [Keien](https://kiss-keien.com/dinner.html) ([menu in English](http://www.w3.org/2019/09/MX-3650FN_20190911_125524.pdf))

## 17 September 

* 8:45-9:00: Agenda updates. Group photo.
* 9:00-10:30: [Merchant and consumer pain points and use cases](https://www.w3.org/2019/Talks/ij-painpoints-201909/#start) (Lawrence and Ian)
* 10:30-11:00: Coffee
* 11:00-12:00: [Web Monetization](https://discourse.wicg.io/t/proposal-web-monetization-a-new-revenue-model-for-the-web/3785) (AdrianHB / Stefan)
* 12:00-13:00: [Rechartering](https://www.w3.org/2019/Talks/ij_recharter_20190917/#start) (NickTR/Ian)
* 13:00-14:00: Lunch
* 14:00-14:30: Web Authentication 2 and payments use cases. See [issue 911: Integrate with Feature Policy and possibly Permissions and define appropriate identifier value for WebAuthn](https://github.com/w3c/webauthn/issues/911)
* 14:30-15:30: Breakout session 2 including coffee at 15:00 
  * Candidates: Rechartering and analysis of merchant/user requirements
* 15:30-16:00 Recap of Breakout sessions
* 16:00-16:30 Wrapup
  * Next meeting (Europe - any volunteers to host?)
  * Review of priorities and actions 

# Notes

* Agenda ideas
   * Retrospective - what's been done so far (facts and figures, highlights and lowlights)
   * Shine a light on SRC v1 - what does it mean, how will it interact with Payment Request and Payment handler
   * Unsticking payment handler progress
   * Web Monetization
   * SRC updates now v1.0 is available. 
   * Will PR API 1.0 be done?
   * New features of 1.1.
   * PSD2 SCA implementation deadline falls 14 September - would be good to reflect on that and learnings for the working group
   * New demos
      * Chrome
   * Japan / Asia payments (e.g., by SWIFT)

# Guests

* Sakiko Suzuki (SWIFT Asia)
* Ciciley Nelson (TSYS)
* Vishal Mehta (Expedia)
* Gerhard Oosthuizen (Entersekt)
* Gildas Le Louarn (Linxo)
* Jeremy Wagemans (Stripe)

# Regrets

* Russell Kendall
* Danyao Wang (Google)