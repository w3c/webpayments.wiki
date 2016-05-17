Status: These are notes from Ian Jacobs on Web Payments WG spec organization. These are intended for discussion and do not represent group consensus.

# Payment Request

## Requirements

* Input data
  * Payment method identifiers and payment method specific data
  * Per payment method amounts
* Security
  * Top-level or with "parent" consent
* Payment Mediator (browser)
  * Payment app registration and unregistration
  * Payment app display 
  * Data caching (shipping address, etc.)
  * User selection of payment app
  * Interaction with payment app (invocation, sending input data
  * Interaction with Web app (sending payment app reponse to Web app)

## Requirements Not Yet Decided

## Good practice

* Secure data through encryption and signatures ([issue 141](https://github.com/w3c/browser-payment-api/issues/141))

# Payment Apps

* See [Payment App Notes](https://github.com/w3c/webpayments/wiki/PaymentApp_Notes)

# Payment Method Identifiers

## Requirements

* Syntax
  * The group has decided to use absolute URLs
* Matching Algorithm
  * Rationale: This algorithm must be understood by both browsers/mediators and payment apps (who announce what they support).

## Requirements Not Yet Decided

* Grouping/Subclassing semantics
* Short aliases

## Good Practices

* Dereferencing

# Payment Methods

## Requirements

* Input data
* Output data

## Requirements Not Yet Decided

* Mandatory data
* Standard mechanism for payment apps to communicate with Web sites ([issue 109](https://github.com/w3c/browser-payment-api/issues/109))

## Good Practices

* Mint identifiers in those specs?