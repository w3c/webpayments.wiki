The Web Payments Working Group meets 19-20 September 2016 during [TPAC 2016](https://www.w3.org/2016/09/TPAC/); see the TPAC meeting page for information about the venue, etc. 

[Registration](https://www.w3.org/2002/09/wbs/35125/TPAC2016/?login) is open until 2 September 2016. [Member-visible list of who has registered](https://www.w3.org/2002/09/wbs/35125/TPAC2016/registrants#WebPayWG).

See also:

* [WPIG meeting page for 22-23 September](https://www.w3.org/Payments/IG/wiki/Main_Page/FTF_Sep2016).

# Goals
Participants welcome to add their goals (please indicate your name).

* Ian Jacobs: Prepare for CFC to advance payment apps to FPWD.
* Ian Jacobs: Determine how to get Payment Request API, PMI, and Basic Card to CR.
* Zach: Leave TPAC with consensus on all the points we need to get payment request API, PMI/manifest, basic card, cash on delivery (new), invoice (new) to CR.
* Adrian: Tokenized Card Payment Method (at least issuer tokenization)

# Agenda

Notes:

* Breakouts on day 2
* Avoid key issue discussion after 3pm on Tuesday due to overlap with AC meeting (both chairs will step away as well as others).
* For breakout sessions, there may not be available rooms but we should be able to find informal space.

## 19 September

* 09:00-09:15 Welcome, agenda review, Amex request
* 09:15-09:45 [Editor report](https://drive.google.com/file/d/0B6Su47MQXuKZbHpJRjc4VS1LY0E/view?usp=sharing) on payment request API and payment method identifiers /manifest status (Zach)
* 09:45-10:30 [Payment App Task Force Update](https://www.w3.org/2016/Talks/ij_tpac2016_apps/) (Ian)
  * [Payment Apps API](https://w3c.github.io/webpayments-payment-apps-api/)
* 10:30-11:00 Break
* 11:00-12:30 Payment request API implementation experience and demos. (Rouslan)
  * Demo of PaymentRequest in Chrome on Android: what's released to the public and what's planned. (Rouslan)
  * Includes from Chinese implementers (Max) (which implements [proposal from Max](https://github.com/w3c/webpayments/tree/gh-pages/proposals/secure-invoke).
  * Samsung demo (Dongwoo)
  * What's necessary to converge with Apple API?
  * Early testing feedback (Shane/Mike5)
* 12:30-13:00 Key payment request API issues (Zach)
* 13:00-14:00 Lunch
* 14:00-15:00 Key payment request API issues continued (Zach)
* 15:00-15:30 Break
* 15:30-17:45 Payment methods (optionally: move push breakout here)
  * [Payment method good practice draft](https://w3c.github.io/webpayments/proposals/method-practice/) (Max)
  * Updates to basic card
  * Cash on delivery (new)
  * Invoice (new)
  * [Samsung Pay](https://maheshkk.github.io/webpayments/proposals/SamsungPay-payment-method.html)(new)
  * 360Pay (new from Qihoo 360)
  * [Tokenized payment specification](https://w3c.github.io/webpayments/proposals/tokenized_cards.html) (Facebook)

## 20 September

To re-allocate:
* Web Payments HTTP API(Manu)
  * [Web Payments HTTP API Next Steps](https://docs.google.com/presentation/d/1MobW3X6vH0MP9SpTE37tDlOnM5hgx3-DgQT1xDWs40U/edit)
  * User interaction is expected to be different for automated payments. Why is there a mediator in this model?
* WG process
  * Weekly call schedule
* Recurring / micropayments. 
  * AdrianHB: While at TPAC want to start conversation on this (e.g., extend WG meeting? Weds breakout session? Thursday IG session?)

Original agenda before day one changes:
* 09:00-09:15 Breakout planning
* 09:15-10:30 Breakout session 1
  * Candidate: [Push payments](https://github.com/w3c/browser-payment-api/issues/224), including [SEPA spec](http://w3c.github.io/webpayments-methods-credit-transfer-direct-debit/), Alipay (Roy). 
    * For background, see [Failure handling](https://github.com/w3c/browser-payment-api/blob/gh-pages/failure-handling.md) from Roy.
    * See also a [pull request from Roy for discussion](https://github.com/w3c/browser-payment-api/pull/223)
    * See also [comments from AHB](https://lists.w3.org/Archives/Public/public-payments-wg/2016Sep/0074.html) with some ideas for a standard way for merchants to track payment status.
  * Candidate: More on payment methods (e.g., tokenization)
* 10:30-11:00 Break
* 11:00-13:00 Breakout session 2 (which may include discussion of key issues)
  * Candidate: PMIs (Zach)
  * Candidate: Browser vendor walk-through of implementation (Rouslan)
* 13:00-14:00 Lunch
* 14:00-14:15 [Overview doc](https://w3c.github.io/webpayments-overview/). Start a CFC?
* 14:15-15:00 Breakout reporting and key issue discussion
* 15:00-15:30 Break (also AC meeting starts)
* 15:30-16:30 Testing (Shane)
* 16:30-17:30 Open discussion

# Candidate topics
* Status of Overview doc?
* [Security considerations](https://github.com/w3c/webpayments/wiki/Security-and-Privacy-Considerations)
* Implementation experience
  * China
* Testing (following discussion of plan in August)
* What would an "advanced card" spec look like? E.g., more security, more filtering options.

## Breakout session ideas
* @@Please add your ideas here

# Conflicts
* AC meeting: Tuesday, Thursday 3-6pm