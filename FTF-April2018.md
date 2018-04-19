# 19-20 April 2018 in Singapore

* [Registration](https://www.w3.org/2002/09/wbs/83744/ftf-reg-201804/) is open! (see [who has registered](https://www.w3.org/2002/09/wbs/83744/ftf-reg-201804/results))
* [WebEx invitation](http://www.w3.org/2018/04/wpwg-singapore.ics) to join remotely. Requires W3C password.

# Venue and Hotel

* [One15 Marina](http://one15marina.com/) in the Novaroom
  * #01-01, 11 Cove Drive, Sentosa Cove, Singapore 098497
* Special room rate available for 20-room block; contact Deric Lim &lt;dericlim@one15marina.com&gt;.
* [Admission letter to the Island for the meeting](http://www.w3.org/2018/04/singapore-admission.pdf), includes some transportation information. Estimate of taxi cost from airport to hotel: S$25

# Remote Logistics

* We have received a request for remote participation; will look into WebEx + a polycom

# Agenda Notes

* Likely to have breakouts (e.g., on both days in the afternoon)
* Make progress on PR API issues in advance
  * Status of feature at risk?
* Tokenization
* Paylib demo?
* Merchant adoption strategy
* Strong Authentication. Should it be part of PR API or outside it?

# Breakout candidate topics (ideally in parallel) - but what can be run in parallel?
* 3-DS Secure then Tokenization
* PR API issues
* Payment Handlers
* Credit Transfer
* ILP

# Agenda (times are local to Singapore which is at UTC+8:00)

Note: People can change breakout sessions they attend at any time!

## Day 1 - Thursday
* 8:30-9:00 Meeting gathers, coffee, any other breakouts?
* 9:00-9:30 Chairs' Welcome, goals of meeting, administrivia [Nick/Adrian]
* 9:30-10:30 Editors' Update on Payment Request [editor - TBC]
  * Removal of currencySystem and question of whether to have a local registry for some codes until they are added to ISO 4217
* 10:30-11:00 Coffee break
* 11:00-11:30 Basic Card, Payment Method Identifiers
  * [Brand selection (issue 49)](https://github.com/w3c/payment-method-basic-card/issues/49). Is selectedNetwork in response data important now?
  * Time to move Basic Card to Note? (We can still use auto-publish with a Note.)
* 11:30-12:30 Editors' Update on Payment Handler, Payment Method Manifest (Ian)
  * Changes since TPAC; demo
* 12:30-13:30 Lunch
* 13:30-15:30 Breakout 1
  * PR API issues
  * 3DS/Strong Auth Amex/[Mastercard Flows](https://www.w3.org/2018/Talks/web-payment-and-3ds2.pdf). We will review the [value proposition](https://github.com/w3c/3ds/wiki/value_prop) and [3DS opportunities](https://www.w3.org/2018/Talks/ij_3ds_201804/3ds-201804.pdf) that have been collected.
* 15:30-16:00 Break
* 16:00-17:30 Plenary discussion of 3DS / strong auth
* Group dinner

## Day 2 - Friday
* 8:30-9:00 Gather, coffee
* 9:00-9:15 Welcome, summary of day 1, review agenda [Chairs]
* 9:15-9:30 Update on SRC/EMVCo [Nick]
* 9:30-12:00 Breakout 2 (with coffee)
  * Payment Handler (Anthony)
  * Tokenization (AHB) Includes encryption, data model, potential convergence of *Pay, discussion of browser support, discussion of data adequacy with respect to TSP APIs.
* 12:00-12:30 Plenary discussion of tokenization (AHB)
* 12:30-13:30 Lunch
* 13:30-14:00 PSD2
  * Regulatory update (NickTR)
  * Credit transfer (VincentK) 
  * PayLater API (VincentK)
  * Conversations about Open Banking APIs and SCA (Ian)
* 14:00-14:30 ILP Update from AHB.
* 14:30-15:00 Any PR API or PH API updates after breakouts?
* 15:00-15:30 Break
* 15:30-16:30
  * Paylib demo [if available then Ian?]
  * BlueSnap demo?
  * Merchant adoption stories and next steps
  * Other topics
     * Discount code (Andre)
     * [VAT?](https://github.com/w3c/payment-request/issues/699)
     * [Elevate Billing Address to PR API?](https://github.com/w3c/payment-request/issues/550)
* 16:30-17:30 Chairs' conclusions - next steps
  * Next FTF: TPAC 2018 in Lyon (22-23 October)

#  Notes for PR API breakout

* Propose text and IDL for merchant validation (and possibly write some backing WPTests at the same time).
* Review the spec text for "paymentmethodchanged" event for supporting private-label credit cards (and possibly tests).
* Hack (like with JS!) on the implementation report by processing the data output from running WPTests.
* Get someone from Google to explain how to implement PaymentAddress.languageCode (by looking at Blink's C++ code!), and turn that into spec prose.
* Gather experience feedback (e.g., from Stripe), and file bugs as needed (along with rough sketches of things we need to solve).

# Guests

* Matt Saxon (Worldpay)
* Guy Krug and Aparna Krishnan (V) (Visa)
* Takashi Minamii (JCB)
* Isaac Yuen (Microsoft, TBC)
* Two more people from Mastercard local to Singapore
* Eden
* Dave Fortney and Ken Friedman (TCH)
* Shunsuke Oka (Rakuten)
* Lawrence Ho (in auth)
* Someone from NAB