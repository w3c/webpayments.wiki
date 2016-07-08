# Minutes
* [7 July](https://www.w3.org/2016/07/07-wpwg-minutes)
* [8 July](https://www.w3.org/2016/07/08-wpwg-minutes)

# Agenda

## Day 1  
* 08.30-09:00 Agenda bash, administrivia
  * Firming up evening meal plans
  * Introductions
* 09:00-10:30 [Payment App Specification](https://w3c.github.io/webpayments/proposals/paymentapps/payment-apps.html). Introduction and primary issues. How do users interact with these when not doing a payment?<br>
* 10.30-11.00 Break<br>
* 11:00-13:00 [Payment Request API](https://w3c.github.io/browser-payment-api/) implementation experience. What have implementers encountered as issues?<br>
* 13:00-14:00 Lunch<br>
* 14:00-15:00 Payment method specs. Review existing ([basic card](http://w3c.github.io/webpayments-methods-card/)) and new (e.g., [basic ct-dd payment](http://w3c.github.io/webpayments-methods-credit-transfer-direct-debit/), [Alipay](https://w3c.github.io/webpayments/proposals/Alipay-payment-method.html))<br>
* 15:00-15:30 Testing Strategy. Reintroduce topic so plan can be developed after FTF meeting<br>
* 15.30-16.00 Break<br>
* 16.00-17:00 [Security review](https://docs.google.com/document/d/1w7ginyzNg-xZUmITK4vzcGUKB4gbMOAvlkWWaRtX14k/edit?pli=1#) (or [PDF](https://lists.w3.org/Archives/Public/public-payments-wg/2016Jul/att-0013/WebpaymentsAPISecurityandPrivacyChecklist.pdf)) based on [TAG self-review checklist](https://www.w3.org/TR/security-privacy-questionnaire/).<br>
* 17:00-17:30 Payment App Spec (continued). Focus on communication and registration.<br>
* 19.00 Dinner
  
## Day 2  
* 08.30-09.00 Agenda bash, administrivia, breakouts
* 09:00-09:20 ["Explainer" text](https://w3c.github.io/webpayments/proposals/wparch/) take-up
* 09:20-09:45 [Payment Method Identifier Spec](https://w3c.github.io/webpayments-method-identifiers/)
  * Review [PMI use cases](https://github.com/w3c/webpayments/wiki/PMI_Notes#use-cases)
  * Bootstrapping the ecosystem
* 09:45-10:30 [Web Payments Core Messages](http://w3c.github.io/webpayments-core-messages/) and [Web Payments HTTP API](http://w3c.github.io/webpayments-http-api/)
  * [Presentation on Core Messages and HTTP API](https://docs.google.com/presentation/d/1a3oiG8H4DMTwhC37BnkA-1OJ90NB2WcZQb12VphqVOo/edit?usp=sharing)  
  * Move to FPWD?
* 10:30-11:00 Break
* 11:00-11:30 [Testing Strategy](https://docs.google.com/presentation/d/1zxqJfXcJR6hH74wYlBTzwNMSoQFUFYmqqeKlFec4LNM/pub?start=false&loop=false&delayms=3000&slide=id.g1156a10a0d_0_107)
* 11:30-12:00 Payment app specification - can we take up as a WG editors' draft?
* 12:00-13:00 Breakouts: Payment Apps, Payment Methods, Payment Method Identifiers)
* 13:00-14:00 Lunch
* 14:00-14:30 Breakout plenary
* 14:30-15:30 Reserved for emerging issues
  * What issues need to be addressed to get payment request API to CR?
* 15:30-16:00 Break
* 16:00-17:00 Actions and next steps

See the list of [Non-postponed, non-low-priority, open issues](https://github.com/w3c/browser-payment-api/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+-label%3A%22Priority%3A+Postponed%22+-label%3A%22Priority%3A+Low%22+)

# Introduction  

The Web Payments Working Group will meet Face to Face in London 7-8 July 2016. This page describes the logistics of the meeting and lays out an agenda for both days.

## Primer for new participants and guests  

New participants to the group and guests for the face-to-face meeting might find it useful to have a summary of work-to-date and links to the working set of documents. 

You can find a history of the group on the main page of our [wiki](https://github.com/w3c/webpayments/wiki) and the scope of our activity laid out in our [charter](http://www.w3.org/Payments/WG/charter-201510.html).  

There is series of wiki articles outlining the [proposed architecture](https://github.com/w3c/webpayments/wiki/A-Payments-Initiation-Architecture-for-the-Web) of the specifications.

### Published working drafts
We arrive at the face to face meeting with published working drafts of three specifications:  
  * [Payment Request API](http://www.w3.org/TR/payment-request/): This specification describes a web API to allow merchants (i.e., web sites selling physical or digital goods) to easily accept payments from different payment methods with minimal integration. User agents (e.g. browsers) will facilitate the payment flow between merchant and user.
  * [Payment Method Identifiers](http://www.w3.org/TR/payment-method-id/): This document defines payment method identifier strings so that components in the payment ecosystem can determine which parties support which payment methods.
  * [Basic Card Payment](http://www.w3.org/TR/payment-method-basic-card/): This specification describes the data formats used by the Payment Request API to support payment by payment cards such as credit or debit cards. 

### Editors' drafts
There are also documents which are editors' drafts (so more current) of specifications, but which have not gone through the W3C's publication process and so are less 'stable' but reflect the most up-to-date conversations in the group.
#### Specifications

* Payment Method Identifiers - https://github.com/w3c/webpayments-method-identifiers
* Payment Request API - https://github.com/w3c/browser-payment-api/
* HTTP API - https://github.com/w3c/webpayments-http-api
* Payments Core Messages - https://github.com/w3c/webpayments-core-messages

#### Payment Method Specifications

* Card - https://github.com/w3c/webpayments-methods-card
* Credit Transfer and Direct Debit - https://github.com/w3c/webpayments-methods-credit-transfer-direct-debit

#### Proposed Specifications

Ther are a further two specifications which remain proposals until being abandoned or adopted as editor's drafts by the WG.

* Payment Apps - https://w3c.github.io/webpayments/proposals/paymentapps/payment-apps.html
* Alipay Payment Method - https://w3c.github.io/webpayments/proposals/Alipay-payment-method.html  

#### Proposed explainer text  

There is also a helpful ["explainer" text](https://w3c.github.io/webpayments/proposals/wparch/) which is still a proposal at time of writing - nevertheless, new participants might find it instructive.


# Admin

* Need name, email company of each participant 1 week in advance.

**[Registration](https://www.w3.org/2002/09/wbs/83744/wpwgftf-201607/) has now closed

* When: 7-8 July 2016, hosted by Visa Europe
* Where: 1 Sheldon Square, London W2 6TT
* [Remote access information](http://www.w3.org/2016/07/wpwg-201607.ics) Password required to access. Participants who do not have access to that information should contact Ian Jacobs.

## Related meetings:

* [Blockchains and the Web W3C Workshop](https://www.w3.org/2016/04/blockchain-workshop/), 29-30 June 2016 at MIT in Cambridge, MA, USA
* [WPIG FTF meeting](https://www.w3.org/Payments/IG/wiki/Main_Page/FTF_Jul2016), 1 July 2016 at MIT in Cambridge, MA, USA

# Accommodations

* Novotel London Paddington - £190.00 (ask for Visa rate)
* Hilton London Metropole - £259 (no Visa rate available on these dates)
* Royal Park Hotel - £191 excl VAT (+20%) (ask for Visa rate)

# Meeting Priorities

* Payment request API and PMIs
* Security review of those specifications
* Payment Apps
* Payment method specifications
* Testing
* HTTP API

# Guests
* Lauren Jones (ISO TC 68)
* Sebastien Seguin-Gagnon (Google)
* Florian Dold (INRIA)
* Robleh Ali, Simon Scorer (Bank of England)
* Faraz Babar (Amex technologies)
* Charlie Craven, Huw Bailey, Ben Smith (Amex network)
* Suki Chana and Ajay Rambocus (GSMA)
* Dapeng and Jiajia (Alibaba)
* Andrea Feinberg (BlueSnap)
* Nicolas Ancot, Pirouz Habibi (replacing FM) (Canton Consulting)
* David Birch (Consult Hyperion)
* Fawad Nisar (Discover) 
* Stefan Thomas, Evan Schwartz (Ripple)