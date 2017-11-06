# WPWG Face-to-Face meeting during TPAC 2017, 6-7 November
## Logistics
* [TPAC home](https://www.w3.org/2017/11/TPAC/)
* [Registration](https://www.w3.org/2002/09/wbs/35125/TPAC2017/). ([Who registered](https://www.w3.org/2002/09/wbs/35125/TPAC2017/registrants))
* [Hotel information](https://www.w3.org/2017/11/TPAC/#venue)

##  Goals

* Communicate progress (on a variety of specifications)
* Ensure shared understanding of roadmap for current deliverables
* Identify and prioritize new topics in scope for the next Working Group charter
* Share early adoption experience, feedback from merchants
* Determine next face-to-face meeting regions and approximate dates

##  Agenda (times are local)
### Monday
* 08:30-09:00 Get settled
* 09:00-09:15 Review Goals, Quick Introductions (Names around the room). Dinner count.
* 09:15-10:30 Payment Request API
  * Implementation status report ([Rouslan](https://docs.google.com/presentation/d/1ADrky3QbO8E6obGCiRrfY8H6qqPE1YQLvRK90bk05GI) & others)
  * ApplePay with PR API demo (Andy Estes)
  * Firefox with PR API demo (Marcos)
  * Test suite status report (Marcos). How are manual tests being handled? Do we have guidance for users of the API on testing their code?
  * [Marcos' CR exit todo list](https://github.com/w3c/payment-request/issues?q=is%3Aissue+is%3Aopen+label%3ACR-Exit)
* 10:30-11:00 Coffee
* 11:00-11:30 Rechartering (NickTR) [[Slides]](https://drive.google.com/file/d/0B0Xnna_l7LZdcXhEdlNBb0VTaVE/view?usp=sharing)
  * Review any comments on [draft charter](https://w3c.github.io/webpayments/proposals/charter-2017)
  * Discuss rechartering process and group decision (see [milestones](https://github.com/w3c/webpayments/wiki/FTF-Nov2017#rechartering-milestones-proposed))
  * Relation to discussion of next features
  * [Specification versioning](https://github.com/w3c/payment-request/issues/625) (Marcos)
  * [HTTP payments](https://lists.w3.org/Archives/Public/public-payments-wg/2017Nov/0007.html) (AdrianHB)
* 11:30-12:30 Payment Request API next steps (AdrianHB)[[Slides]](https://adrianhopebailie.github.io/downloads/tpac2017-next-steps.pptx)
  * Review [postponed issues](https://github.com/w3c/payment-request/issues?q=is%3Aopen+is%3Aissue+label%3A%22Priority%3A+Postponed%22) and relation to charter scope
  * Review [candidate features](https://github.com/w3c/payment-request/issues?q=is%3Aopen+is%3Aissue+label%3A%22Future+Candidate+Feature%22)
  * Discount codes (Andre Lyver)
  * Webkit implementation topics (Andy Estes)
    * Custom events for payment methods (see [proposal from Rouslan](https://lists.w3.org/Archives/Public/public-payments-wg/2017Oct/0013.html))
    * Fine-grained error reporting
    * Merchant-provided default shipping addresses
    * Address validation after payment authorization.
  * [Possible to update total and displayItems before show?](https://github.com/w3c/payment-request/issues/639)
  * [PR API support for billing address?](https://github.com/w3c/payment-request/issues/27#issuecomment-337064813)
* 12:30-13:30 Lunch
* 13:30-15:00 Payment Request API next steps (continued)
* 15:00-15:30 Coffee
* 15:30-17:00 Payment apps
   * 20 minutes: Web-based payment app demo ([Rouslan](https://docs.google.com/presentation/d/1hVtZdC66y6OTN3N5B1tURgSn5plbrPRmXoYke-WwqYs) and Manash) + questions raised through implementation.
   * 35 minutes: Review [payment app issues](https://github.com/w3c/payment-handler/issues) (Ian; [draft slides](http://www.w3.org/2017/Talks/tpac2017-payment-apps/tpac2017-apps.pptx))
   * 20 minutes: Web Payments Polyfill ([slides](https://docs.google.com/presentation/d/12NP7fviZz04A_i1lYX78knZ9GvLQlCK5mRAeaJV1WkM/edit)) (Manu)
     * Demos: [Payment App](https://payment-handler.demo.digitalbazaar.com/) and [Merchant](https://payment-merchant.demo.digitalbazaar.com/)
     * Videos: [All Polyfill Demos](https://www.youtube.com/watch?v=Yb-gWT1t1Rg)
   * [Issue 645](https://github.com/w3c/payment-request/issues/645) and [issue 639](https://github.com/w3c/payment-request/issues/639) from Stripe
   * 10 minutes: Getting [Payment Method Manifest](https://w3c.github.io/payment-method-manifest/) to FPWD. ([Rouslan](https://docs.google.com/presentation/d/1FY3mvlkR3ftxefRYH54fIWdCmLUAmuvexyIaeJgIikQ))
* 17:00-17:30 Review and adjust tomorrow's agenda. Ensure contentious topics covered before 3pm
* 18:30 Farm and Vine Bistro

## Tuesday
* 08:30-09:00 Get settled
* 09:00-10:30 Payment Methods
  * 25 minutes: Credit transfer payment method (Matt and Cyril). ([Slides](https://www.w3.org/2017/Talks/ct-20171107/) and demo)
  * 25 minutes: Demo of [Interledger payment method](https://w3c.github.io/webpayments/proposals/interledger-payment-method.html) (AdrianHB)
  * 25 minutes: [Encrypted Card](https://github.com/w3c/webpayments-methods-tokenization/wiki/encrypted_card) (Olivier)
* 10:30-11:00 Coffee
* 11:00-12:30 Network tokenization (Manash)
    * Demo (Manash/Sachin) and report on experience. See [tokenized card wiki](https://github.com/w3c/webpayments-methods-tokenization/wiki/Tokenized-Card) and slightly different draft[network tokenization spec](https://w3c.github.io/webpayments-methods-tokenization/index.html).
    * What are the adoption interests from merchants, gateways, and payment app providers?
    * 3DS 2.0, UX, Regulatory overview, Benefits to W3C members [slides](http://www.w3.org/2017/Talks/emv-3ds-w3c.pptx)
    * How can 3DS 2.0 scale through PR API. Note: We plan to continue this session as a [Wednesday breakout](https://www.w3.org/wiki/TPAC/2017/SessionIdeas#3DS_2.0.2C_Web_Authentication.2C_and_Payment_Request)
    * Also mention: Dynamic Basic Card Payment Method idea
* 12:30-13:30 Lunch
* 13:30-14:30 Address issues that have come up. 
    * Data privacy; see [issue 641](https://github.com/w3c/payment-request/issues/641) and [issue 629](https://github.com/w3c/payment-request/issues/629) and [issue 632](https://github.com/w3c/payment-request/issues/632).
    * [Data privacy protections](https://github.com/w3c/payment-request/pull/628#issuecomment-331249756)
* 14:30-15:00 Enumerate list of "new topics" for revised charter (Ian)
* 15:00-15:30 Coffee break and **start of AC meeting for AC reps**
* 15:30-16:00 Merchant adoption (Ian, Molly)
  * Merchant adoption strategy and resources
* 16:00-16:30: Next face-to-face meetings (Ian)
  * Asia between Q2/Q3 2018?
  * TPAC 2018 is in Lyon 22-26 October 2018.
* 16:30-16:35: PAG planning
  * In response to exclusions we will launch a PAG after TPAC.
  * For discussion: moving HTTP payment specs to NOTE, to simplify the PAG process.
* 16:35-17:00 Wrap-up (Nick)

# Guests
* Aiki Matsushita, DDS
* Ryan Watkins, MasterCard
* Etienne Bomcke, Ingenico
* Jeff Gipson, Pulse
* George Danforth, Pulse
* James MacWhyte, Bread
* Aaron Voisine, Bread
* Rahul Deshpande, 3DS 2.0
* Brian Piel, 3DS 2.0
* Robert Reany, 3DS 2.0
* Jayakumar Krishnasamy, CA Technologies
* Young Yang, Wells Fargo
* Hayato Watanabe, Hamamatsu Shinkin Bank


# Rechartering milestones (proposed)
* 6-7 November: Working Group discusses [draft charter](https://w3c.github.io/webpayments/proposals/charter-2017)
* 16 November: Call for Consensus in WG regarding new charter; announce "charter in development" to AC
* 27 November: Working Group decision recorded 
* 29 November: W3M discussion of new charter
* 4 December: Start AC review of new charter until 15 January, extending WG through March 2018.
* Late January or early February: Relaunch WG
