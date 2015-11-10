What follows is an **entirely abstract** Payment Initiation Architecture, made up of a number of components and describing their interaction and interfaces. Each component fulfils a role in the initiation of a payment and has some set of minimal capabilities but no assumptions are made in the architecture about how these will be implemented or deployed or how the communications between components will be performed.

In other words, different implementations of this architecture may result in components running on entirely different physical systems communicating over network boundaries or, in the other extreme, the same physical system assuming the role of a number of components with communication simply crossing process boundaries.

This architecture is designed to address the scope of work of the W3C Web Payments Working Group and is **therefor not an architecture for end-to-end payments on the web**. The edge components will interface with payment service providers in order to facilitate a payment in the majority of implementations and deployments.

Following the description of each component is a detailed component diagram and then a selection of implementation and deployment examples to illustrate how the architecture may be implemented.
