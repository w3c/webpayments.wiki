During the F2F meeting in Sapporo, we heard about a number of different "registration" scenarios.

The WG will need to consider which, if any, of these should be tackled by the group and their relative priority.

> Note: there is no consensus on whether any of these mechanisms should be included in the scope
> of the groups work. If the group decides to pursue some of them it isn't necessary that the
> group chooses to support all of them.

## Registration of payment method
This allows a new way of paying to be installed into the user agent. For example, adding support for bobspay.com to be used as a way of paying.

## Registration of user's payment details
This allows a site to add the details for a particular user into a payment method already installed. For example, if the UA already has the ability to pay with a credit card then this would allow a bank site to register a user's specific credit card details (PAN, etc.)

## Registration of "wallet" service
This allows a "wallet" service (which might be online or local) to be installed into the user agent. For example, if alicewallet.com wants to provide wallet services instead of using a browser provided wallet then this would allow the user agent to know how to use the service.

# Concerns

1. How are payment instruments registered? An API call? A platform-specific mechanism?
1. How are payment instruments shared between different browser brands? A discovery process? An export mechanism?