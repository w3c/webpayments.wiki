These notes reflect discussion among Jason Normore, Andre Lyver, Rouslan Solomakhin, and Ian Jacobs about Web Payments WG [issue 3](https://github.com/w3c/browser-payment-api/issues/3), [issue 4](https://github.com/w3c/browser-payment-api/issues/4), [issue 178](https://github.com/w3c/browser-payment-api/issues/178), [issue 29](https://github.com/w3c/browser-payment-api/issues/29). 

# Design principles
* Keep the simple case of one total simple.
* Support the communication of data from the merchant, but allow the mediator and payment apps to manage display and user interaction.
* Allow merchants, payment methods, and payment apps to handle most currency issues.

# Proposal

## Proposed changes to Payment Request API

* In addition to “total” in PaymentDetails, add [optional] “total” to PaymentMethodData.
* Add an event “paymentmethodchange” so that the merchant can update the payment request based on user selection of payment method.
* Add a statement that the mediator MAY display different totals when displaying payment method information.
* Add a statement that the merchant SHOULD verify that the total in the payment response matches the merchant’s expectations.

## Proposed points for future payment app specification

* Add a statement that the payment app MAY display different totals when displaying payment method information.