The mission of the Web Payments Working Group, part of the [Web Payments Activity](http://www.w3.org/Payments/), is to make payments easier and more secure on the Web. See the [goals below](#goals) and the [charter](http://www.w3.org/Payments/WG/charter-201510.html) for more information. See also the [Developer Portal](https://github.com/w3c/payment-request-info) for introductions, code examples, and more developer resources. The Working Group has also published a [FAQ](https://github.com/w3c/payment-request-info/wiki/FAQ).

# Deliverables

## Formally Adopted by the Working Group and in Development

* [Payment Request API](https://w3c.github.io/payment-request/): This specification describes a web API to allow merchants (i.e., web sites selling physical or digital goods) to easily accept payments from different payment methods with minimal integration. User agents (e.g. browsers) will facilitate the payment flow between merchant and user. 
  * The Working Group is developing a [test suite](https://w3c-test.org/submissions/3441/payment-request/); for details about how you can contribute to it, see [the test plan for the Payment Request API](https://github.com/w3c/payment-request/blob/gh-pages/test-plan.md#test-plan--payment-request-api) and see the [July 2016 presentation](https://docs.google.com/presentation/d/1zxqJfXcJR6hH74wYlBTzwNMSoQFUFYmqqeKlFec4LNM/pub?start=false&loop=false&delayms=3000#slide=id.p) on testing strategy.
* [Payment Method Identifiers](https://w3c.github.io/payment-method-id/): This Recommendation-track document defines payment method identifier strings so that components in the payment ecosystem can determine which parties support which payment methods.
* [Basic Card Payment](https://w3c.github.io/webpayments-methods-card/): This specification describes the data formats used by the Payment Request API to support payment by payment cards such as credit or debit cards. The Working Group intends for this specification to become a W3C Note.
* [Payment Handler API](https://w3c.github.io/payment-handler/): This specification third party payment apps to the Payment Request API ecosystem. It defines how users register payment apps with user agents, how user agents support the display of information about payment options the user can select to handle the payment request, how the user selects a payment app, and how communication takes place between user agents and payment apps to fulfill the requirements of the underlying Payment Request API. This specification is being developed within the [Payment Apps Task Force](https://github.com/w3c/payment-handler/wiki).
* [Payment Method Manifest](https://w3c.github.io/payment-method-manifest/), which payment method owners publish to describe the software ecosystem for a payment method.

## In Development but Not Yet Formally Taken Up

* [Tokenized Card Payment](https://w3c.github.io/webpayments-methods-tokenization/index.html), which describes the data formats used by the PaymentRequest API to support payment by tokenized payment cards. Developed by the [Tokenization Task Force](https://github.com/w3c/webpayments-methods-tokenization/wiki).
* [Payment Method Encryption](https://w3c.github.io/webpayments-crypto/). Developed by the [Tokenization Task Force](https://github.com/w3c/webpayments-methods-tokenization/wiki).
* [3D Secure task force](https://github.com/w3c/3ds/wiki); see early draft of [3-D Secure 2 with Payment Request API](https://w3c.github.io/3ds/index.html).
* [Credit Transfer](http://w3c.github.io/webpayments-methods-credit-transfer-direct-debit/): This specification describes the data formats used by the Payment Request API to support payment by credit transfers (e.g., via SEPA, BACS, ACH, CHAPS, etc.).
* See [additional proposals not yet taken up by the WG](https://github.com/w3c/webpayments/tree/gh-pages/proposals).

## No Longer In Development

* A [Web Payments Overview](https://w3c.github.io/webpayments-overview/) describes the Web Payments Working Group view of its work.
* [Web Payments HTTP API 1.0](https://w3c.github.io/webpayments-http-api/) and [Web Payments HTTP Messages 1.0](https://w3c.github.io/webpayments-http-messages/) which describe how to initiate payments outside of a browser.
  * Issues lists for [HTTP API](https://github.com/w3c/webpayments-http-api/issues) and [Messages](https://github.com/w3c/webpayments-http-messages/issues)

# Milestones

See the [May 2018 priority list](https://github.com/w3c/webpayments/wiki/Agenda-20180503#draft-priorities)

# Milestones

The group anticipates the following:

* Payment Request API: Recommendation by Q4 2018.
* Payment Method Identifiers: Recommendation by Q4 2018.
* Basic Card Payment: May finalize when PR API advances to Recommendation.
* Payment Handler API: Candidate Recommendation by Q4 2018
* Payment Method Manifest: Candidate Recommendation by Q4 2018
* Tokenized Card Payment: 2018
* Encryption: 2018
* Credit Transfer: 2018
* Interledger Payment: 2018

# Goals
The Web Payments WG is committed to deliver technical specifications that cover three main areas:

1. a set of messages that can be used to accomplish a payment,
2. message flows for the initiation and, where scheme-permitting, confirmation or completion of a payment, and
3. an Application Programming Interface (API) to allow Web applications to participate in these flows.

Improved interoperability between payer and payee systems will offer a number of benefits:

* A better checkout experience for users, particularly on mobile devices. The standards should facilitate automation, one approach to improving the user experience.
* Streamlined payment flow, which is expected to reduce the percentage of transactions abandoned prior to completion ("shopping cart abandonment").
* Easier adoption of payment instrument improvements (e.g., related to security) or new payment instruments.
* Added value through machine-readable digital payment requests and payment responses.


# [[How the Working Group Works|How-the-Working-Group-works]]

[Working Group participants](https://www.w3.org/2004/01/pp-impl/83744/status) hold regular [[meetings|Meetings]], for which proceedings are public. The Working Group uses Github to manage the majority of the group's activity, notably for specifications, issues, and actions. However, a small number of actions are at times recorded in the W3C [action tracking tool](https://www.w3.org/Payments/WG/track/actions/open). Read more about [[how the Working Group works|How-the-Working-Group-works]].