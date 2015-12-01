What follows is an **entirely abstract** Payment Initiation Architecture, made up of a number of components and describing their interaction and interfaces. Each component fulfils a role in the initiation of a payment and has some set of minimal capabilities but no assumptions are made in the architecture about how these will be implemented or deployed or how the communications between components will be performed.

In other words, different implementations of this architecture may result in components running on entirely different physical systems communicating over network boundaries or, in the other extreme, the same physical system assuming the role of a number of components with communication simply crossing process boundaries.

This architecture is designed to address the scope of work of the W3C Web Payments Working Group and is **therefore not an architecture for end-to-end payments on the web**. The edge components will interface with payment service providers in order to facilitate a payment in the majority of implementations and deployments.

### Definitions

While the Web Payments WG charter provides definitions for digital wallet, digital payment scheme and digital payment instrument early indications are that these terms have alternate definitions amongst different stakeholder groups and the ambiguity that arises from their use is confusing and results in misunderstandings with regard to the function of each component.

To avoid this, the document explicitly avoids using any of these terms. The list below is provided to help the reader cross reference this document with previous work within the Web Payments activity.

| Current Terminology  | Previous Terminology | Definition |
|---|---|---|
| Payment App  | Payment Instrument | A piece of software that enables a payer to make payments (usually provided by the payer's PSP) |
| Payment Method  | Payment Scheme | A way of paying. A system and set of rules for payments. A payment app may support one or more payment methods |
| Payment Mediator  | Digital Wallet | Coordinates the flow of messages between a payee’s application and the payer’s payment apps |

These definitions are intentionally brief although a full description of the [[functions of each of these components|Components]] is available.