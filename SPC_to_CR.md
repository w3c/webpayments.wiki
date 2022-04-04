# Plan for advancing SPC to Candidate Recommendation
## Status

This is a draft with no consensus. The author is creating a plan for discussion at the WPWG's May meeting.

## Goal

* Advance Secure Payment Confirmation (SPC) to Candidate Recommendation.

## Issues

* See [issues to address in v1](https://github.com/w3c/secure-payment-confirmation/issues?q=is%3Aissue+is%3Aopen+-label%3A%22after-v1%22+)

## Dependencies

* See [W3C Process Transitioning to Candidate Recommendation](https://www.w3.org/2021/Process-20211102/#transition-cr)
* Our Charter indicates a dependency on EMVCo. We have coordinated with the EMVCo 3DS Working Group, leading to the integration of SPC into 3DS version 2.3. In addition, we are addressing issues they raised based on implementation experience.
* Our Charter indicates a dependency on Open Banking groups. We have been meeting with these groups during the development of SPC.
* Ensure in sync with Web Authentication WG; see [WebAuthn liaison issues](https://github.com/w3c/secure-payment-confirmation/issues?q=is%3Aissue+is%3Aopen+label%3A%22WebAuthn+liaison%22)

## Requirements

* Evaluate [requirements](https://github.com/w3c/secure-payment-confirmation/blob/main/requirements.md) and determine if they have been met or why not.

## Horizontal review

* See [how to get horizontal reviews](https://www.w3.org/Guide/documentreview/#how_to_get_horizontal_review)
* Ensure [security/privacy self-review](https://github.com/w3c/secure-payment-confirmation/blob/main/security-privacy-questionnaire.md) is up-to-date
* Request privacy review and resolve [privacy issues](https://github.com/w3c/secure-payment-confirmation/issues?q=is%3Aissue+is%3Aopen+label%3Aprivacy-needs-resolution)
* Request i18n review and resolve [i18n issue](https://github.com/w3c/secure-payment-confirmation/issues?q=is%3Aissue+is%3Aopen+label%3Ai18n-tracker)
* Request WAI review and resolve [accessibility issue](https://github.com/w3c/secure-payment-confirmation/issues?q=is%3Aissue+is%3Aopen+label%3Aa11y-tracker)
* Request security review and resolve [security issue](https://github.com/w3c/secure-payment-confirmation/issues/12)

### Completed

* [Call for horizontal review](https://lists.w3.org/Archives/Public/public-payments-wg/2021Sep/0003.html) (7 September 2021)
* Positive [TAG review](https://github.com/w3ctag/design-reviews/issues/675#issuecomment-1039354818)

## Features at risk
* None at this time.

## Document how implementation experience will be shown

* Stripe experiment
* Adyen / Airbnb experiment
* Modirum experience
* Question: Second browser engine

# Timeline

* 4-30 April: 
   * Chairs and Editors develop proposals for [SPC issues to be addressed in v1](https://github.com/w3c/secure-payment-confirmation/issues)
   * Editors review and update [security/privacy self-review](https://github.com/w3c/secure-payment-confirmation/blob/main/security-privacy-questionnaire.md)
* 3-5 May: WPWG meeting. Anticipate coordination discussions on privacy, Web Authentication issues. Review plans for each issue.
* 6-19 May: Incorporate changes to specification for any resolved issues.
* 19 May - 10 June: 
   * Call for additional horizontal review of SPC of changes since 7 September 2021. 
   * Develop plan for how implementation experience will be shown
   * Identify any features at risk
* 10 June - 1 July: Resolve remaining horizontal issues.
* 7 July - 14 July: Call for Consensus to WPWG to advance to Candidate Recommendation
* 8 August: Begin process of handling any formal objections.
* 12-16 September: TPAC 2022. Address formal objections if not yet done.
* Announce decision regarding proposal to go to CR
* Request transition to advance to CR.
