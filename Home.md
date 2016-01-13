The mission of the Web Payments Working Group, part of the [Web Payments Activity](http://www.w3.org/Payments/), is to make payments easier and more secure on the Web. See the [charter](http://www.w3.org/Payments/WG/charter-201510.html) for more information.

## Goals
The Web Payments WG is committed to deliver technical specifications that cover three main areas:

1. a set of messages that can be used to accomplish a payment,
2. message flows for the initiation and, where scheme-permitting, confirmation or completion of a payment, and
3. an Application Programming Interface (API) to allow Web applications to participate in these flows.

It's expected that browsers, kiosks, and other point-of-payment interfaces will support these technical specifications. It's also expected that websites and payment service providers (PSPs) will transition over time to supplement and eventually replace their existing payment interfaces and APIs to use these standard and secure ways for their users to make transactions.

### Current status
The working group is now creating documents and diagrams that detail various real-world [payment flows](https://github.com/w3c/webpayments/wiki/Flows), so we can prioritize which payment flows the APIs will support.

Concurrently, members of the working group are working on proposals for the architecture and technical details of the APIs. We have two main efforts that focus on different solutions. Once these different camps have solidified their proposals, the working group as a whole will evaluate the features of each to verify that it satisfies the principle payment flows we identify, and merge the best parts of each proposal into a single set of coherent technical specifications. These specifications will be published for open review.

We have set 22 March 2016 as our goal for finalizing this initial step, publication as an official W3C First Public Working draft (FPWD).

For more details, please see these resource pages:
* [[Work Plan for March 2016 deliverables|Work-Plan-for-March-2016-deliverables]]
* [[Payment Flows|Flows]]
* [[A Payments Initiation Architecture for the Web|A-Payments-Initiation-Architecture-for-the-Web]]

### Specification Proposals
There are two competing technical approaches proposed. They are not yet a precise 1:1 match in focus.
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