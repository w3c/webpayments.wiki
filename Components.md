The following components make up the architecture of an abstract system required to perform the payment initiation functions defined in the [Web Payments Working Group flows](https://github.com/w3c/webpayments/tree/gh-pages/PaymentFlows):

* Payment App
* Payment App Host
* Payment Mediator
* Payer Interface
* Payee Interface

This set of components would normally sit between the Payment Service Providers (PSPs) of the payer and payee. However, for some payment schemes such as Bitcoin, the components communicate directly into the scheme's infrastructure.

### Diagram

![See PlantUML source in Wiki git repo](https://raw.githubusercontent.com/wiki/w3c/webpayments/architecture/img/component_diagram.png)

###Payment App

The basic building block of the architecture is the Payment App. A Payment App is an application provided by the payer’s Payment Service Provider. The Payment App facilitates a payment on behalf of the payer using one or more payment methods (@@IJ: include examples of payment methods here@@). The Payment App communicates information about supported payment methods with the [[Payment Mediator|Components#payment-mediator]].

As part of facilitating payment, a Payment App may render a user interface and/or take advantage of one or more other IO channels for payer or third-party interaction (e.g., payment service provider). In some cases and where supported by a payment method, a Payment App may be able to facilitate a payment without immediate user interaction based on prior payer consent. (Example: A Web of Things scenario where the payer is a machine capable of executing payments in accordance with predefined rules and logic).

The composition of a Payment App will be platform and deployment dependent and many aspects of how the Payment App communicates with the host, interacts with the payer and payee, and communicates with third-party services will be determined by the implementer who provides the [[Payment App Host|Components#payment-app-host]], as an execution environment for the app, and the [[Payment Mediator|Components#payment-mediator]], that mediates all interactions between the Payment App and other components.

_Implementation Note_: Storing information about supported payment methods in a manifest (as opposed to querying the Payment App directly to determine if it supports a payment request) allows the [[Payment Mediator|Components#payment-mediator]] to ultimately select a single Payment App to process the payment without the need to invoke any of the apps during this process.

###Payment App Host

The Payment App Host provides the execution environment for the Payment App, such as (@@IJ: Include examples here@@).

The Payment App Host may be tightly integrated with other components such as the [[Payment Mediator|Components#payment-mediator]] and [[Payer Interface|Components#payer-interface]] or may be one or more separate systems hosting individual [[Payment Apps|Components#payment-app]] or a combination of these.

###Payment Mediator

A payee requests payment via the [[Payee Interface|Components#payee-interface]], which causes the Payment Mediator to co-ordinate the flow of messages between the [[Payee Interface|Components#payee-interface]], [[Payer Interface|Components#payer-interface]] and the selected [[Payment App|Components#payment-app]]. The payment request includes information about the terms of the offer and accepted payment methods. 

The Payment Mediator evaluates the payment request, identifies suitable Payment Apps, and through an implementation-dependent algorithm selects a single [[Payment App|Components#payment-app]] to facilitate the payment. The algorithm is likely to involve user interaction (including prior consent). The Payment Mediator passes the payment request to the selected [[Payment App|Components#payment-app]].

In some implementations the Payment Mediator may also facilitate interaction between the [[Payment App|Components#payment-app]] and the [[Payer Interface|Components#payer-interface]].

###Payer Interface

The Payer Interface is the component that provides the payer with the ability to interface with the [[Payment Mediator|Components#payment-mediator]] and [[Payment App|Components#payment-app]]. This allows these components to receive payer input to their processes if the implementation and deployment supports it.

**Example:** in a Web Browser this may take the form of a rendered HTML UI.

###Payee Interface

The Payee Interface is the component that interfaces with the payee. This may be in the form of an API that the payee calls to request a payment.

**Example 1:** in a Web browser this would be a WebIDL API.  
**Example 2:** in the case of a machine to machine implementation and deployment it may be a Web API, accessed via HTTP.