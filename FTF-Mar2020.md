**NOTE**: Due to widespread travel restrictions, the Working Group at their 5 March teleconference resolved to transform this face-to-face agenda into a remote-first meeting. Details forthcoming.

# Remote-first Agendas

* [Registration for the remote first meeting](https://www.w3.org/2002/09/wbs/83744/wpwg-remote-2020/) and [who registered](https://www.w3.org/2002/09/wbs/83744/wpwg-remote-2020/results)

# Minutes

* [30 March on payment handlers](https://www.w3.org/2020/03/30-wpwg-minutes.html)
* [31 March on SRC](https://www.w3.org/2020/03/31-wpwg-minutes.html)
* [1 April on authentication, payment handlers, and open banking](https://www.w3.org/2020/04/01-wpwg-minutes.html)
* [2 April on merchant feedback, open banking](https://www.w3.org/2020/04/02-wpwg-minutes.html)

## Reading / preparation materials

### For all days

* **[Please Review Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)**


### For Day 1

* [Payment Handler Privacy Threat Model](https://w3c.github.io/webpayments/proposals/privacy-threat-model.html)
* [Payment Handler Proposals](https://github.com/w3c/payment-handler/wiki/2020-Mar-proposed-changes), derived in part from the privacy threat model
* [Payment Handler issues list](https://github.com/w3c/payment-handler/issues/) (for reference during discussion).

### For Day 2

* For background on SRC: [EMV® SRC Understanding the Basics](https://www.youtube.com/watch?v=-z9OE8-NdxU)
* [Proposed architecture for SRC through PR API](https://github.com/w3c/src/wiki/ProposedArchitecture)
* [SRC issues list](https://github.com/w3c/src/issues) (for reference during discussion).

## Logistics

* 3-5pm UTC. See calendar information for WebEx details
* The meeting will not be recorded. 
* irc.w3.org in #wpwg (minutes, attendance)
* See also W3C's [Continuity of Operations under Travel Restrictions](https://www.w3.org/Guide/meetings/continuity.html)

## 30 March

Objective: Reach consensus on a series of proposals related to payment handler behavior based on a privacy analysis.

Topics:

* 10m: Welcome, Attendance, Video, Timekeeping (NickTR)
* 95m: [Privacy assessment](https://w3c.github.io/webpayments/proposals/privacy-threat-model.html) and proposals in sections 1 and 2 of [Payment Handler Proposals](https://github.com/w3c/payment-handler/wiki/2020-Mar-proposed-changes). (Led by Chrome Team; [slides on payment handlers](http://www.w3.org/2020/Talks/chrome-handlers-20200330.pdf))
* 15m: Combining Web Authentication and Payment Handler Gestures(Adrian Hope-Bailie, [slides from Adrian](http://www.w3.org/2020/03/ahb-webauthn.pdf)).

If useful: [Slides with all proposals and discussion points of proposals](https://www.w3.org/2020/Talks/ij_ph_proposals/summary.pdf)

## 31 March

Objective: Reach consensus on an architecture for doing SRC through Payment Request API.

Topic:

* SRC ([proposed architecture](https://github.com/w3c/src/wiki/ProposedArchitecture), [draft flows](http://www.w3.org/2020/Talks/mc-src-20200331.pdf)) (Jonathan Grossar and Tomasz Blachowicz)

## 1 April

Objectives:

* Informational updates around Web Authentication
* Synthesis of joint task force discussion to engage full WG on key topics, notably on possible capability  requirements.

Topics:

* 20m: [Skip-the sheet proposal](https://bit.ly/PaymentRequestSkipTheSheet) and [JIT Install Proposal](https://docs.google.com/document/d/1bzhh14E1DuJGYrueFhg87decGwvpPQz7D9mLzW8Yif4/edit?usp=sharing) (Sahel Sharifymoghaddam <sahel@google.com>; see [slides](https://docs.google.com/presentation/d/1mH90qis3nD3FyzbsHjx9zpnZF88SMQzGhLr0EaxXrGE/edit?usp=sharing) or [PDF version](http://www.w3.org/2020/Talks/sahel-ph-20200330.pdf))
* 60m: Web Authentication WG update (Tony Nadalin)
   * Cross-origin iframe
   * WG update (direction)
* 30m: [Update from the joint WebAuthn / WPWG task force](http://www.w3.org/2020/Talks/ij_webauthnpay_20200331/w3c.pdf) (Ian Jacobs). See also Adrian's [proposal related to combining gestures](http://www.w3.org/2020/03/ahb-webauthn.pdf)
* 15m: STET update (precursor to 2 April call). (Hervé Robache; see [Hervé's slides](https://www.w3.org/2020/Talks/hr-stet-20200401.pptx))

## 2 April

Objectives:
* Hear merchant feedback on Payment Request API and what else may be needed.
* Rekindle engagement around open banking APIs with PR API.

Topics:

* A **[short survey for meeting feedback](https://www.w3.org/2002/09/wbs/83744/feedback-202004/)** is available for attendees
* Quick FYI: Check out the [security analysis of Web payments](https://github.com/w3c/payment-request/issues/903); Master's thesis from @crowgames.
* 45m: Sumantro Das (Sr. Director, Product, 1-800-FLOWERS.com, Inc.) ([slides](http://www.w3.org/2020/Talks/sd-flowers-20200402.pdf) and Q&A)
* 75m: Open Banking
  - 20m: Open Banking UK Update and FAPI (Chris Michael, [notes from Chris](https://lists.w3.org/Archives/Public/www-archive/2020Apr/0000.html))
  - 20m: Berlin Group update and SCA deployments ([Berlin Group slides](http://www.w3.org/2020/Talks/berlin-20200402.pdf))
  - 15m: SWIFT / ISO 20022 updates on open banking and identity, etc. (Kris Ketels, [Kris' slides](http://www.w3.org/2020/Talks/ketels-20200402.pdf))
* A few minutes at the end
    * Wrap-up
    * Next call: 16 April

# HISTORICAL: Original Agendas (FTF)

This information is left here for archival purposes, but this meeting will not take place as originally scheduled.

## 30-31 March WPWG Face-to-face meeting

### Preparation
* Reading list
* **[Please Review Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)**

### Day 1 - 30th March
* 8:30-9:00 Get settled, laptop set up, coffee fuelling etc
* 9:00-9:15 Chair welcome, round the table introductions, administrivia
* 9:15-9:30 Review of agenda, goals, breakout session ideas. Note two day code-a-thon to follow
* 9:30-10:00 Payment request and payment handler deployment update
* 10:00-10:30 Payment handler privacy analysis.
* 10:30-11:00 Coffee break
* 11:00-13:00  Payment handler feature proposals based on privacy and usability analyses. Goal is to understand whether there is consensus on proposed mitigation strategies, especially among payment handler distributors, browser implementers, and security and privacy experts.
* 13:00-14:00 Lunch
* 14:00-15:00 Card security payment task force
  * Update on SRC payment method
* 15:00-15:30 Coffee break
* 15:30-17:00 Breakout session 1
* 17:00-17:20 Recap on breakouts
* 17:20-17:30 Closing day 1

### Day 2 - 31st March
* 8:45-9:00: Agenda updates. Group photo.
* 9:00-10:30: Authentication
  * Update from the WebAuthn WG (Tony Nadalin)
  * Update from the joint task force on payments use cases for Web Authentication (Likely Ian)
* 10:30-11:00: Coffee
* 11:00-12:00: Open banking insights (Chris Michael)
* 12:30-13:00: Code-a-thon prep
* 13:00-14:00: Lunch
* 14:00-14:30 Getting implementation traction
  * How do we get more merchant implementations?
  * What are we missing? 
* 14:30-15:00: Action planning - moving our recommendation track documents along
* 15:00-16:00 Wrapup
  * Next meeting (TPAC)
  * Stay tuned for Merchant BG
  * Review of priorities and actions 



## 1-2 April WPWG code-a-thon

This meeting is intended for WPWG participants who code to work together (with meeting guests) on user experiences for different payment method and authentication flows. See the [November 2019 call for use cases](https://lists.w3.org/Archives/Public/public-payments-wg/2019Nov/0041.html).

There is no cost for guests to attend this meeting.

Note: In parallel, the Web Payment Security IG will hold a 1-day meeting on 1 April.

### Ideas for projects

* Airbnb: integrate card on file into PR API UX
* Airbnb: use PR API for account creation
* Chrome: payment app selector user interface in the browser. In other words, the sheet is reduced to a selector.
* Chrome: Preferred payment handler.
* Chrome: Minimal UX payment handler
* Chrome: Payment handler that installs another payment handler or hands execution to another payment handler.
* Chrome: How to store authentication results for future reference from a payment handler (and/or embedded iframe). For example, some identity information stored in indexDB.
* Ian: ShowCheckoutButtons. Addresses privacy issues; let's user select a payment handler first, before merchant calls PR API. Merchants could control color palette of the selector (or other customizations such as the name of the primary action button).
* Chrome: Show UX when the merchant calls PR API (like microphone icon used to show that mic is active). Click on the icon to set the default payment handler for the site.
* Chrome: New consent / awareness behaviors based on privacy analysis.
* Chrome: Clarify for user status when payment handler window is open (e.g., things a web page cannot do such as blur the browser top nav bar).
* STET: Open banking API flow (cf diagrams)	   
* Payment handler updates instrument information in the background.   
* Payment handler unregisters itself once payment instrument is no longer available.
* Mobile money use cases


# Participation

* Participants are encouraged to review the [W3C Code of Ethics and Professional Conduct](https://www.w3.org/Consortium/cepc/).

# Agenda notes

* Consent to pay fulfilled through Web Authentication gesture
* Review value proposition of PR API and PH API
* Minimal UI demo (AHB)
* Demos by guests
* Status of modal dialog proposal / any update on UX research?
* Open Banking API updates
* Merchant perspectives on implementing SCA
* Merchant in Irish market
* Merchant BG update
* Machine learning in the browser and payments (e.g., edge computing, high performance risk analysis on the client)