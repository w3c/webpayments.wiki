The mission of the Web Payments Working Group, part of the [Web Payments Activity](http://www.w3.org/Payments/), is to make payments easier and more secure on the Web. See the [charter](http://www.w3.org/Payments/WG/charter-201510.html) for more information.

## Goals
The Web Payments WG is committed to deliver technical specifications that cover three main areas:

1. a set of messages that can be used to accomplish a payment,
2. message flows for the initiation and, where scheme-permitting, confirmation or completion of a payment, and
3. an Application Programming Interface (API) to allow Web applications to participate in these flows.

It's expected that browsers, kiosks, and other point-of-payment interfaces will support these technical specifications. It's also expected that websites and payment service providers (PSPs) will transition over time to supplement and eventually replace their existing payment interfaces and APIs to use these standard and secure ways for their users to make transactions.

### Current status
The Working Group is developing a number of resources to help guide the API development:

* Representation of popular [payment flows](https://github.com/w3c/webpayments/wiki/Flows) will help us ensure that the APIs will support priority flows.
* [[A Payments Initiation Architecture for the Web|A-Payments-Initiation-Architecture-for-the-Web]] intends to create a shared understanding of basic architectural expectations and some frequently used terminology.

Concurrently, participants are working on proposals for the architecture and technical details of the APIs. We have two main efforts that focus on different solutions. Once they have solidified their proposals, the Working Group as a whole will evaluate the features of each to determine whether they satisfy the priority payment flows (and how easily). The group will then chart a course forward (e.g., identifying areas where there is already strong consensus, combining features into a single specification, etc.). Our goal is to publish a single architecture (via a small number of specifications) as a First Public Working Draft around 29 March 2016. We will invite broad public review of these early drafts.

For more details about the group's evolving plan, please see [[Work Plan for March 2016 deliverables|Work-Plan-for-March-2016-deliverables]].

### Specification Proposals
These are the specifications of the two proposals that are being developed in parallel. They differ in both scope and approach, and thus are shedding light on [issues](https://github.com/w3c/webpayments/issues) that the Working Group will address as part of preparing for First Public Working Draft.

* **Web Payments Community Group proposal:**
 * [Web Payments Messaging 1.0](http://web-payments.github.io/web-payments-messaging/)
 * [Web Payments Browser API 1.0](https://web-payments.org/specs/source/web-payments-api/)
 * [Web Payments HTTP API 1.0](http://web-payments.github.io/web-payments-http-api/)
* **Web Incubator Community Group proposal by Google and Microsoft:**
 * [Payment Request Architecture](http://wicg.github.io/paymentrequest/specs/architecture.html)
 * [Payment Method Identifiers) (outline and issues only](http://wicg.github.io/paymentrequest/specs/method-identifiers.html)
 * [Payment Request API](http://wicg.github.io/paymentrequest/specs/paymentrequest.html)

##[[Meetings|Meetings]]
Teleconference (telcon) meetings are open to participation by Web Payments WG members. The minutes are publicly available on the group mailing list.

Regular meetings are conducted via conference calls and IRC. Face to face meetings will be scheduled as required. See sidebar for next meeting.
[[More details...|Meetings]]

##Tools
Unlike the Web Payments Interest Group, the consensus within the working group was to use the toolset provided within Github to manage the majority of the group's activity, including this wiki. Some members raised concerns around access to the <http://github.com/> domain - we will monitor this closely as a group and revisit the tooling if this proves a barrier to member participation. 

##Actions
Actions are currently captured in the w3c's [action tracking tool](https://www.w3.org/Payments/WG/track/actions/open), which has the advantage of being integrated into the irc channel ("trackbot"). Whether we should move to using Github issues is an open question.