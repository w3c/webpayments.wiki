The mission of the Web Payments Working Group, part of the [Web Payments Activity](http://www.w3.org/Payments/), is to make payments easier and more secure on the Web. See the [charter](http://www.w3.org/Payments/WG/charter-201510.html) for more information.

## Goals
The Web Payments WG is committed to deliver technical specifications that cover three main areas:

1. a set of messages that can be used to accomplish a payment,
2. message flows for the initiation and, where scheme-permitting, confirmation or completion of a payment, and
3. an Application Programming Interface (API) to allow Web applications to participate in these flows.

Improved interoperability between payer and payee systems will offer a number of benefits:

* A better checkout experience for users, particularly on mobile devices. The standards should facilitate automation, one approach to improving the user experience.
* Streamlined payment flow, which is expected to reduce the percentage of transactions abandoned prior to completion ("shopping cart abandonment").
* Easier adoption of payment instrument improvements (e.g., related to security) or new payment instruments.
* Added value through machine-readable digital payment requests and payment responses.

### Current Status

* The Working Group met Face-to-face in February 2016; see a [blog post summarizing the meeting](https://www.w3.org/blog/wpwg/2016/03/04/fpwd/) as well as minutes from [day 1](https://www.w3.org/2016/02/23-wpwg-minutes) and [day 2](https://www.w3.org/2016/02/24-wpwg-minutes).
* The Working Group [[plans|Work-Plan-for-March-2016-deliverables]] to publish First Public Working Drafts in early April of a [Payment Request API](https://w3c.github.io/browser-payment-api/specs/paymentrequest.html). The Working Group will also decide which [companion specifications](https://w3c.github.io/browser-payment-api/) to publish at the same time.
 * [Payment Request API Architecture](https://w3c.github.io/browser-payment-api/specs/architecture.html)
 * [Payment Method Identifiers](https://w3c.github.io/browser-payment-api/specs/method-identifiers.html)
 * [Basic Card Payment](https://w3c.github.io/browser-payment-api/specs/basic-card-payment.html)
* The Working Group is documenting [payment flows](https://github.com/w3c/webpayments-flows/wiki) to evaluate the API and begin the work of creating documentation to help developers understand how to use the API.
* The Working Group plans to continue to work on a number of topics that are unlikely to be addressed in FPWD documents:
  * Payment application registration (see [registration types](https://github.com/w3c/webpayments/wiki/RegistrationTypes)).
  * HTTP API for making payments

The Working Group is developing a number of resources to help guide the API development:

* [[A Payments Initiation Architecture for the Web|A-Payments-Initiation-Architecture-for-the-Web]] intends to create a shared understanding of basic architectural expectations and some frequently used terminology. Note: Part of this work may be folded into an [architecture specification](https://w3c.github.io/browser-payment-api/specs/architecture.html).

##[[How the Working Group Works|How-the-Working-Group-works]]

[Working Group participants](https://www.w3.org/2004/01/pp-impl/83744/status) hold regular [[meetings|Meetings]], for which proceedings are public. The Working Group uses Github to manage the majority of the group's activity, notably for specifications, issues, and actions. However, a small number of actions are at times recorded in the W3C [action tracking tool](https://www.w3.org/Payments/WG/track/actions/open). Read more about [[how the Working Group works|How-the-Working-Group-works]].

### Work Developed in Community Groups 
Two Community Groups have been developing specifications, some of which may be taken up by the Working Group.

* **Web Payments Community Group:**
 * [Web Payments HTTP API 1.0](http://web-payments.github.io/web-payments-http-api/)
* **Web Incubator Community Group:**
 * [Payment App Registration](https://github.com/WICG/paymentrequest/blob/gh-pages/docs/registration.md)
