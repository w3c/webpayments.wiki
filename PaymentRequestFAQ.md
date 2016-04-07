**Status**: This (**draft**) FAQ was created to accompany the First Public Working Draft of the Payment Request API specification. Questions? Please write to public-webpayments-wg@w3.org.

# Questions about Payment Request API

## What problems does the specification address?

Buying things on the web, particularly on mobile, can be a frustrating experience for users. Every web site has its own flow and its own validation rules, and most require users to manually type in the same set of information over and over again. Likewise, it is difficult and time consuming for developers to create good checkout flows that support various payment schemes.

## How does the Payment Request API address these issues?

The group's drafts include an [overview of the anticipated user experience](https://w3c.github.io/browser-payment-api/specs/architecture.html#overview-of-anticipated-user-experience).

## What are the scenarios where Web sites can use the API?

The API can be used in any scenario where someone (e.g., a merchant, an app developer, an individual) wishes to request payment from the user.

## What payment methods does the API support?

The API is intended to support a large number of payment methods. The Working Group's [flows task force](https://github.com/w3c/webpayments-flows/wiki) is working to ensure that the API will work for widely deployed and emerging payment methods.

## How do I make the API work with my payment method?

To use a payment method with this API, the following information will be required:

* One or more identifiers for that payment method; see the [Payment Method Identifier specification](http://www.w3.org/TR/payment-method-id/).
* Descriptions of what data will be carried by the Payment Request API through the payment request and response.

The Working Group's [Basic Card Payment specification](http://www.w3.org/TR/payment-method-basic-card/) illustrates how to write a specification for a payment method. The Working Group anticipates publishing such specifications for a variety of payment methods, but others may also publish their own payment method specifications.

# Questions about Publication

## What does First Public Working Draft Mean?

The [W3C Recommendation Track Process](https://www.w3.org/2015/Process-20150901/#Reports) describes the steps and requirements to advance from First Public Working Draft to final Recommendation. 

First Public Working Drafts are generally incomplete and do not yet represent Working Group consensus. W3C publishes them to encourage early review and feedback on the general direction of the work. 

## What are the open issues the Working Group will address?

Please see the [Payment Request API issues list](https://github.com/w3c/browser-payment-api/issues). Markers in the draft specifications also refer to these issues.

## How can I provide feedback on the specifications?

We invite people who are not Working Group participants to send comments to public-payments-wg@w3.org, a mailing list with a [public archive](https://lists.w3.org/Archives/Public/public-payments-wg/).

Working Group participants may also use GitHub.

# Questions about Schedule

## When will we see implementations?

We expect early implementations before the end of 2016. Broader adoption will require additional time.

## When will the specifications be finalized as W3C Recommendations?

The [Working Group charter](https://www.w3.org/Payments/WG/charter-201510.html) sets the expectation that the Recommendations will be published in November 2017.

# General Questions about the Web Payments Working Group

## Are these the only deliverables of the Web Payments Working Group?

No. The Working Group anticipates publishing additional specifications to complete this set around the Payment Request API. The Working Group expects to develop additional payment method specifications for a variety of payment methods (beyond basic card payments), as well as a test suite to promote interoperability.

In addition, per its [charter](https://www.w3.org/Payments/WG/charter-201510.html), the Working Group anticipates working on an HTTP API for payments.