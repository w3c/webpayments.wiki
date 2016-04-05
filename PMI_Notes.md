Status: These are notes from Ian Jacobs on Payment Method Identifiers. These are intended for discussion and do not represent group consensus.

# Design Goals

* Limit computational requirements to identifier equivalence testing.
  * The definition of equivalence may vary in complexity, but the goal is to limit implementation requirements to that comparison.
* Embed no semantics in the identifier
  * Do not use identifier syntax to create hierarchies.
  * Do not require other forms of comparison beyond equivalence to determine the relationship between identifiers.

# Performance Goals

* Limit the need to access the network.

# Other considerations

* URLs make it possible to associate useful resources with these identifiers (e.g., payment method specifications). However, there is a cost to servicing URIs. That cost may be high in practice (even if there is guidance to implementations NOT to dereference these URIs automatically).