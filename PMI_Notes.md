Status: These are notes from Ian Jacobs on Payment Method Identifiers. These are intended for discussion and do not represent group consensus.

# Design Goals

* Limit computational requirements to identifier equivalence testing.
  * The definition of equivalence may vary in complexity, but the goal is to limit implementation requirements to that comparison.
* Embed no semantics in the identifier
  * For example, do not use identifier syntax to create hierarchies.

# Performance Goals

* Limit the need to access the network.