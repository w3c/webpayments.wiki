The WPWG FTF meeting during [TPAC 2018](https://www.w3.org/2018/10/TPAC/).

# Registration
* [Registration](https://www.w3.org/2002/09/wbs/35125/TPAC2018/) is open. See [who has registered](https://www.w3.org/2002/09/wbs/35125/TPAC2018/registrants#WebPay).
* Please review: [Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)
* IRC: irc.w3.org, #wpwg

# Objectives

1. Advance core payment request, payment method identifiers specifications to PR
    * Review steps to Rec and review blockers
    * Leave TPAC with a clear short timeline to call for consensus on PR with ownership on action items

1. Advance payment handler specification to CR
    * Review steps to Rec and review blockers to CR
    * *NTR comment: likely much more open debate. Implementations only just coming through*
    * Leave TPAC with a clear short timeline to call for consensus on CR

1. Assess and promote group health
    * New joiners up to speed and able to contribute (meeting protocol, familiarity with specifications, who is who)
    * Group consensus comfortable with direction and progress
    * Major issues called out, discusses, and leadership/ownership to resolution agree ("who is going to help us fix this?")
    * Broader engagement (how to gain contributions from more of the group)

1. Share progress on newer work and invite comment and review
    * Tokenisation
    * Authentication and 3DS

1. Foster industry adoption
    * Clear goals and roadmap to moving ecosystem to using the standard 
    * **OR** understand blockers and face into them *(features? implementations? missing ecosystem players)*

# Agenda
## 22 October 
* 8:30-9:00 Get settled, laptop setup. Please review: [Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)
* 9:00-9:30 Chair welcome, review meeting objectives, success criteria, administrativa (e.g., dinner count), use of breakouts. (NickTR)
* 9:30-10:30 Payment Request API Update (Marcos)
  * Status of [features discussed in Singapore](https://github.com/w3c/payment-request/issues?q=is%3Aissue+is%3Aopen+label%3ACR-Exit)
  * [Implementation report](https://w3c.github.io/test-results/payment-request/all.html)
  * Firefox demo (Marcos)
  * [Drop supportedTypes](https://github.com/w3c/payment-method-basic-card/issues/59)? Can merchants use retry() after a hard decline of the card (because it is, say, credit rather than debit)?
  * What does canMakePayment mean?
  * Readiness to request to advance to Proposed Recommendation. Do we need a new Call for Implementations first if substantive changes?
* 10:30-11:00 Coffee break
* 11:00-12:00 Payment Handler API (Ian and Rouslan). [Payment handler update slides](https://www.w3.org/2018/Talks/ij_tpac_ph/#start)
* 12:00-13:00 European Payments
  * [PSD2 XS2A/Open Banking API Update](http://www.w3.org/2018/Talks/hr_psd2_stet-201810.pdf) (25 mins, Herve Robache). Importance of payment handlers to EU payments
  * [Open Banking UK Perspectives](http://www.w3.org/2018/Talks/cm-openbank-20181022.pptx) including Request to Pay (RTP) (15 mins, Chris Michael)
  * [PayLater](http://www.w3.org/2018/Talks/vk_paylater_20181022.pdf) (5-10 mins, Vincent Kuntz). Should we work on a PayLater payment method spec?
* 13:00-14:00 Lunch
* 14:00-15:00 Card Payment Security (Jonathan Grossar)
  * [Perspectives on card payment security](http://www.w3.org/2018/Talks/jg-security-20181022.pdf) (Jonathan Grossar)
  * [Facebook tokenization demo](http://www.w3.org/2018/Talks/roym-token-20181022.pptx) (Roy McElmurry)
  * [Tokenization update slides](https://www.w3.org/2018/Talks/ij_tpac_tokenization/#start). (Facebook demo 15-20 mins, Ian) 
* 15:00-15:30 Coffee
* 15:30-17:30 Breakout session (Salon Lumière, Level -1 - Lumière)
  * Candidate: canMakePayments() alignment
  * Candidate: More on payments in Europe
  * Candidate: Deeper dive on card payment security / [EMVCo SRC](https://lists.w3.org/Archives/Public/public-payments-wg/2018Oct/0016.html) and how we should organize moving forward.
* 17:30-17:45 Recap of breakouts; agenda updates for tomorrow
* 19:30 [Cafe des Fédérations](http://restaurant-cafedesfederations-lyon.com/). [8-9-10 rue Major Martin, Lyon](https://goo.gl/maps/F3hN3hPTveG2)

## 23 October 

* 9:00-9:15 Agenda updates. Group photo.
* 9:15-10:30 Risk Analysis and the Web (with the Web Authentication WG). (Ian)
  * [Payment Risk Analysis on the Web slides](https://www.w3.org/2018/Talks/ij_tpac_auth/#start)
  * Questions for clarification: will WebAuthN have access to same authenticators as native apps? Are there any compatiblity restrictions envisioned?
* 10:30-11:00 Coffee
* 11:00-12:00 Merchant and User Adoption (NickTR)
  * [Shopify's experiment and findings](https://engineering.shopify.com/blogs/engineering/shaping-the-future-of-payments-in-the-browser) + [slides](https://docs.google.com/presentation/d/1WN-E6OG6wJUlYx0L-XJxccs5Q0ANKmKMcOnTdvURrFE/edit?usp=sharing) (Krystian)
  * [Visual identity task force update slides](https://www.w3.org/2018/Talks/ij_tpac_visual/#start) (Ian)
  * See [draft deployment FAQ](https://github.com/w3c/webpayments/wiki/prapi-deployment-faq). (Ian)
Based on [GitHub thread kicked off by Verizon](https://github.com/w3c/payment-request/issues/774) about managing branded buttons according to platforms (versus rate limiting). See also [proposal re: browser-generated buttons](https://github.com/w3c/payment-request/issues/777) and [more ideas from Shopify](https://github.com/w3c/payment-request/issues/777#issuecomment-423643505). 
  * Chairs and Team Contact seeking volunteers to help with general introductory material (about Web payments, how to contribute, status information). (As part of this effort, we are considering an [update to Web Payments Overview](https://github.com/w3c/webpayments/wiki/overview_revision_2018) but also welcome a broader discussion.)
* 12:00-13:00 Exploratory topics
  * [Web Monetization](http://www.w3.org/2018/Talks/ahb_monetization_20181023.pdf) (Demo by AHB of Coil product and [proposed specification](https://interledger.org/rfcs/0028-web-monetization/))
  * [Universal payment tokens](http://www.w3.org/2018/Talks/ahb_tokens_20181023.pdf) designed for pre-authorized push-payments on the Web. (AHB)
* 13:00-14:00 Lunch
* 14:00-15:00 Breakout session including coffee at 15:00 (Salon Lumière, Level -1 - Lumière)
  * Candidate: I18N WG discussion of string language and direction. Replacement for languageCode? 
  * Candidate: What areas of the world should we be looking at for adoption (e.g., China, India)?
  * Candidate: User experience needs for PR API deployment (continuation of the adoption topic)
  * Candidate: Bank payments and payment handlers
  * Candidate: PR API version 2 features
    * Enhance basic card to allow merchant to selectively exclude data in response? See [issue 97](https://github.com/w3c/payment-request/issues/97). This may be a general requirement, but we can start in a revision of Basic Card.
    * Cart images, primary/secondary label. See [issue 761](https://github.com/w3c/payment-request/issues/761)
    * [Vat ID](https://github.com/w3c/payment-request/issues/699)
    * Split tender.
    * Discount codes. See [issue 145](https://github.com/w3c/payment-request/issues/145)
    * Refactoring of the APIs?
  * Candidate: Exploratory topics follow-up?
  * Candidate: Group ways of working

* 15:00-16:00 Tokenisation next steps in plenary
* 16:00-16:30 Wrapup
  * Review of priorities (see [priorities from May 2018](https://www.w3.org/blog/wpwg/2018/05/03/singapore-recap/))
  * Where to contribute (e.g., payment handler prototypes, card security prototypes, web authentication prototypes)
  * Any new or closed task forces

# Other participation

## In-person guests
* Emil Lundberg, Yubico (Tuesday)
* Hervé Robache, STET
* Bastien Latge, EMVCo
* Bryan Luo, Amazon
* David Ballaschk, ECB/Bundesbank
* Rolf Lindemann, Nok Nok

## Remote
* Matt Detert
* Adam Solove
* Berlin Group
