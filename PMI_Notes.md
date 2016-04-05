Status: These are notes from Ian Jacobs on Payment Method Identifiers. These are intended for discussion and do not represent group consensus.

# Requirements

These are proposed in the PMI specification:

* It must be possible for the Working Group to mint a payment method identifier for any payment method.
* It must be possible for the anyone to mint a payment method identifier for a payment method under their control.
* It should be possible to use a standard short string to identify common payment methods.
* It must be possible for someone minting a non-standard identifier to make it globally unique in a cost-effective manner.

# Design Goals

* The only computational requirement for identifiers is equivalence testing.
  * The definition of equivalence may vary in complexity, but the goal is to limit implementation requirements to that comparison.
  * Any short form identifier should be mappable into a "full form" identifier for equivalence testing.
* Embed no semantics in the identifier
  * Do not use identifier syntax to create hierarchies.
  * Do not require other forms of comparison beyond equivalence to determine the relationship between identifiers.
* Other semantics are specified outside the identifiers
  * For example, if we include the ability for a merchant or payment application to indicate "do not support" a payment method, this information would be recorded outside of the identifiers.
* Limit the need to access the network.

# Other considerations

* URLs make it possible to associate useful resources with these identifiers (e.g., payment method specifications). However, there is a cost to servicing URIs. That cost may be high in practice (even if there is guidance to implementations NOT to dereference these URIs automatically).

# Stories

* At checkout on her favorite online store, Mary has an option to choose Visa. The merchant accepts both Visa Credit and Visa Debit.
* At checkout on her favorite online store, Mary has an option to choose between Visa Credit and Visa Debit.
* BigShop accepts many forms of Visa payment except one sub-brand (due to terms and conditions).
