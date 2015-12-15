What follows is an **entirely abstract** Payment Initiation Architecture, made up of a number of components and describing their interaction and interfaces. Each component fulfils a role in the initiation of a payment and has some set of minimal capabilities but no assumptions are made in the architecture about how these will be implemented or deployed or how the communications between components will be performed.

In other words, different implementations of this architecture may result in components running on entirely different physical systems communicating over network boundaries or, in the other extreme, the same physical system assuming the role of a number of components with communication simply crossing process boundaries.

This architecture is designed to address the scope of work of the [W3C Web Payments Working Group](http://www.w3.org/Payments/WG/charter-201510.html) and is **therefore not an architecture for end-to-end payments on the web**. The edge components will interface with payment service providers in order to facilitate a payment in the majority of implementations and deployments.

### Definitions

While the [Web Payments WG charter](http://www.w3.org/Payments/WG/charter-201510.html) provides definitions for digital wallet, digital payment scheme and digital payment instrument early indications are that these terms have alternate definitions amongst different stakeholder groups and the ambiguity that arises from their use is confusing and results in misunderstandings with regard to the function of each component.

Further, the digital wallet metaphor has proven to be difficult to replicate on the Web for the following reasons:
* In the physical world it is not practical for users to have multiple wallets. On the Web this is possible and for there to be a copies of the same payment instrument in more than one wallet.
* In the physical world the process of deciding how to pay is not done by the wallet, it is done by the user. On the Web the process of selection can be facilitated by digital algorithms that are capable of processing complex data and relationships to assist the user in deciding how to pay.
* In the physical world a user selects a payment instrument directly because this what is held in their wallet. On the Web the user is more likely to pick some abstraction of their payment instrument that may itself represent multiple payment instruments.

To deal with this, the architecture proposes **a single payment mediator and multiple payment apps to replace the digital wallet**.

Payment apps specify which payment methods they support and in this way the payment mediator (knowing which payment methods the payee supports) can present the user with a choice of apps that can be used for the payment. This app selection replaces the payment instrument selection from a wallet in the physical world however it's possible for payment apps that hold multiple payment instruments to either present the user with a second set of choices to choose a payment instrument or use some intelligent selection process to make this choice for the user.

The table below is provided to help the reader cross reference this document with previous work within the Web Payments activity. **Please keep in mind that there is not a one-to-one mapping from the previous terminology to the current terminology**, as the modeling is fundamentally different. For example, a Payment App now encapsulates Payment Instruments as an implementation detail (with respect to the core architecture); Payment App is not just a new term for Payment Instrument.

| Current Terminology  | Previous Terminology | Definition |
|---|---|---|
| Payment App  | Digital Wallet & Payment Instruments | A piece of software that enables a payer to make payments (usually provided by the payer's PSP) |
| Payment Method  | Payment Scheme | A way of paying. A system and set of rules for payments. A payment app may support one or more payment methods |
| Payment Mediator  | Digital Wallet & Payment Instruments | Coordinates the flow of messages between a payee’s application and the payer’s payment apps |

Next section: [[Architecture components|Components]].
