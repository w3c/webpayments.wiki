The mission of the Web Payments Working Group, part of the [Web Payments Activity](http://www.w3.org/Payments/), is to make payments easier and more secure on the Web. See the [goals below](#goals) and the [charter](http://www.w3.org/Payments/WG/charter-201510.html) for more information.

# Deliverables

* The Working Group has formally published a Recommendation-track document for in-browser payments:
  * [Payment Request API](https://w3c.github.io/browser-payment-api/): This specification describes a web API to allow merchants (i.e., web sites selling physical or digital goods) to easily accept payments from different payment methods with minimal integration. User agents (e.g. browsers) will facilitate the payment flow between merchant and user. The Working Group has also published a [FAQ](https://github.com/w3c/payment-request-info/wiki/FAQ).
* The Working Group has also published these supporting specifications:
  * [Payment Method Identifiers](https://w3c.github.io/webpayments-method-identifiers/): This Recommendation-track document defines payment method identifier strings so that components in the payment ecosystem can determine which parties support which payment methods.
  * [Basic Card Payment](https://w3c.github.io/webpayments-methods-card/): This specification describes the data formats used by the Payment Request API to support payment by payment cards such as credit or debit cards. The Working Group intends for this specification to become a W3C Note.
  * [Payment Handler API](https://w3c.github.io/payment-handler/): This specification third party payment apps to the Payment Request API ecosystem. It defines how users register payment apps with user agents, how user agents support the display of information about payment options the user can select to handle the payment request, how the user selects a payment app, and how communication takes place between user agents and payment apps to fulfill the requirements of the underlying Payment Request API. This specification is being developed within the [Payment Apps Task Force](https://github.com/w3c/payment-handler/wiki).
* A [Web Payments Overview](https://w3c.github.io/webpayments-overview/) describes the Web Payments Working Group view of its work.
* The Working Group has taken up additional work but not yet published these formally:
  * [Payment Method Manifest](https://w3c.github.io/payment-method-manifest/), which payment method owners publish to describe the software ecosystem for a payment method.
  * [Basic Credit Transfer Payment](http://w3c.github.io/webpayments-methods-credit-transfer-direct-debit/): This specification describes the data formats used by the Payment Request API to support payment by credit transfers (e.g., via SEPA, BACS, ACH, CHAPS, etc.).
  * [Tokenized Card Payment](https://w3c.github.io/webpayments-methods-tokenization/index.html), which describes the data formats used by the PaymentRequest API to support payment by tokenized payment cards. 
* The Working Group has also formally published two specifications for out-of-browser payments (currently not prioritized):
  * [Web Payments HTTP API 1.0](https://w3c.github.io/webpayments-http-api/) and [Web Payments HTTP Messages 1.0](https://w3c.github.io/webpayments-http-messages/) which describe how to initiate payments outside of a browser.
 * See [additional proposals not yet taken up by the WG](https://github.com/w3c/webpayments/tree/gh-pages/proposals).
* The Working Group is developing a [test suite](https://w3c-test.org/submissions/3441/payment-request/); for details about how you can contribute to it, see [the test plan for the Payment Request API](https://github.com/w3c/browser-payment-api/blob/gh-pages/test-plan.md#test-plan--payment-request-api) and see the [July 2016 presentation](https://docs.google.com/presentation/d/1zxqJfXcJR6hH74wYlBTzwNMSoQFUFYmqqeKlFec4LNM/pub?start=false&loop=false&delayms=3000#slide=id.p) on testing strategy.

# Experimentation and Implementation

* See [Developer Information for Payment Request API](https://github.com/w3c/payment-request-info)
* Ecommerce website demo and source code [VeggieShop](https://github.com/pjbazin/wpwg-demo)
* Web Payment App demo and source code [WhiteCollar](https://github.com/pjbazin/wpwg-demo/tree/master/WhiteCollar)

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


#[[How the Working Group Works|How-the-Working-Group-works]]

[Working Group participants](https://www.w3.org/2004/01/pp-impl/83744/status) hold regular [[meetings|Meetings]], for which proceedings are public. The Working Group uses Github to manage the majority of the group's activity, notably for specifications, issues, and actions. However, a small number of actions are at times recorded in the W3C [action tracking tool](https://www.w3.org/Payments/WG/track/actions/open). Read more about [[how the Working Group works|How-the-Working-Group-works]].