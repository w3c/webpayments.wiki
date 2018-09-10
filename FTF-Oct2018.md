Placeholder for WPWG FTF meeting during [TPAC 2018](https://www.w3.org/2018/10/TPAC/).

# Registration
* [Registration](https://www.w3.org/2002/09/wbs/35125/TPAC2018/) is open. See [who has registered](https://www.w3.org/2002/09/wbs/35125/TPAC2018/registrants#WebPay).
* Please review: [Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)

# Objectives

STATUS: this is a DRAFT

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

**TODO** review objectives with group, gain consensus, review agenda against objectives *(are we going to achieve what we are aiming for?)*


# Agenda

STATUS: This is a DRAFT

* Seeking session owners
* Seeking breakout session ideas

## 22 October 
* 8:30-9:00 Get settled, laptop setup. Please review: [Antitrust and Competition Guidance](https://www.w3.org/Consortium/Legal/2017/antitrust-guidance)
* 9:00-9:30 Chair welcome, review meeting objectives, success criteria, administrativa (e.g., dinner)
* 9:30-10:30 Payment Request API Update (Marcos?)
  * Status of [features discussed in Singapore](https://github.com/w3c/payment-request/issues?q=is%3Aissue+is%3Aopen+label%3ACR-Exit)
  * [Test suite report](https://w3c.github.io/test-results/payment-request/all.html)
  * Readiness to request to advance to Proposed Recommendation
* 10:30-11:00 Coffee break
* 11:00-12:00 Payment Handler API (Ian and Rouslan)
  * Chrome demos (including just-in-time registration and single handler optimization)
  * Discussion of key issues for WG feedback
  * Payment handler demos or plans?
  * Update on implementation plans
* 12:00-13:00 European Payments
  * Open Banking API Update (Herve Robache, perhaps others)
  * Payment handler connections to these APIs
  * PayLater (VincentK?)
  * Request To Pay?
* 13:00-14:00 Lunch
* 14:00-15:00 Card Payment Security (Ian)
  * Tokenization. Spec updates. Facebook demo (Roy) 
  * 3DS. Spec updates. FIDO and 3DS. See also auth discussion (tentative) tomorrow. (Jonathan)
* 15:00-15:30 Coffee
* 15:30-17:30 Breakout session
  * Candidate: Deeper dive on card payment security.
  * Candidate: I18N WG discussion of string language and direction. Replacement for languageCode?
* 17:30-17:45 Recap of breakouts; agenda updates for tomorrow
* Group dinner

## 23 October 

* 9:00-9:15 Agenda updates
* 9:15-10:30 User authentication (with the Web Authentication WG).
  * See [Notes on Authentication](https://github.com/w3c/webpayments/wiki/Authentication)
* 10:30-11:00 Coffee
* 11:00-12:00 Merchant and User Adoption
  * Visual identity. User education and increasing trust in the sheet. Should the sheet provide more merchant identity (e.g., favicon-style)? Should the "Pay" button provide more browser identity (e.g., message pop-up style)?
  * Shopify's experiment (Krystian/Andre)
  * What areas of the world should we be looking at for adoption (e.g., China, India)?
* 12:00-13:00 Exploratory topics
  * PR API version 2 features
    * Refactoring of the APIs?
    * Discount codes. See [issue 145](https://github.com/w3c/payment-request/issues/145)
    * Cart images, primary/secondary label. See [issue 761](https://github.com/w3c/payment-request/issues/761)
  * Web Monetization (Interledger demo by AHB)
  * General purpose / universal token designed for the Web. (AHB)
  * [Update to Web Payments Overview](https://github.com/w3c/webpayments/wiki/overview_revision_2018)
* 13:00-14:00 Lunch
* 14:00-16:00 Breakout session including coffee 
* 16:00-16:30 Wrapup

# Agenda ideas

* PR API to Proposed Recommendation
  * Implementation status (and report), especially of features discussed in Singapore
  * Are we ready to go to PR?
* Version 2 features for PR API?
  * Refactoring of the APIs?
  * Discount codes. See [issue 145](https://github.com/w3c/payment-request/issues/145)
  * Enhance basic card to allow merchant to selectively exclude data in response? See [issue 97](https://github.com/w3c/payment-request/issues/97). This may be a general requirement, but we can start in a revision of Basic Card.
* Card Payment Security
  * Next steps data and relation to 3DS (cf Singapore discussion)
  * Joint meeting with the Web AuthN WG? (TUESDAY given attendance)
* Payment Handler
  * Half day allocated to payment handler? Should this be extended into Wednesday?
  * Roadmap and implementation timelines for payment handler
  * Registration good practice and just-in-time registration
* PSD2
  * Discussion with Berlin Group and STET? Harmonization of APIs (VincentK)?
  * PayLater API
* Adoption (both merchant and user side)
  * Visual identity
  * User education and increasing trust in the sheet.
  * What areas of the world should we be looking at for adoption (e.g., China, India)?
* Exploratory topics
  * Web Monetization (Interledger demo by AHB)
  * General purpose / universal token designed for the Web. (AHB)
* WG dinner likely to be Monday

# Other participation

## In-person guests
* Emil Lundberg, Yubico (Tuesday)
* Hervé Robache, STET
* Bastien Latge, EMVCo
* Bryan Luo, Amazon
* David Ballaschk, ECB/Bundesbank

## Remote
* Matt Detert

# Postponed

* SRC (until such time as the technical specification is publicly available)