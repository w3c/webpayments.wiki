This page is a working page to keep track of the emerging thoughts from the Flows Tasks Force as it reviews each of the legacy flows to see how well the proposals cater for the interactions required.

#3DS 1.0
The proposed flows don't address 3DS authentication directly, although there is nothing stopping these interactions occurring outside of the proposed flows. This obviously add complexity for merchants and users though.

#Tokenisation
The proposed flows don't allow for transient tokenisation of card details in their vanilla form.

One option to support this might be to allow registration of a Payment Application that supports tokenisation as part of the payment flow. This however would mean that it would not have access to the card details stored in the existing wallets, e.g. part of form fill or other PAN based wallet.

Another option might be for the architecture to support a payment 'pipeline' where the primary Payment Application provides the details to a secondary Payment Application for additional processing. This might allow for different payee and payer PSPs to participate in the flow at the client side.

#PayPal
Many of the existing PayPal flows are not pure 'push' payments. The payment is authorised in the browser, but the execution of the payment is initiated from the merchant site using a REST, SOAP or NVP request. Therefore the merchant will need to be able to handle these types of requests themselves rather than receive a generic acknowledgement message. We will need to ensure that the flows can therefore be proxied by a Merchant PSP as the aggregation of many payment methods.

The other PayPal flows are pure HTML hyperlinks that invoke a PayPal payment page. These don't allow for split authorisation/capture as is expected in various situations, e.g. goods that are shipped later.

#Masterpass
This flow type is not supported by the WG flows and significant rework the MasterPass wallet flows would be required to fit in with the proposal. It needs to be established if it is the aim of the WG to 'Shim' these legacy flows or to petition the wallet providers to accelerate adoption of the standards.

#PSP Hosting
A key part of today's ecosystem is the ability for merchant to delegate the entire processing of all payments their Payment Service Provider. This simplifies the merchant integration in that it doesn't need to understand the details of each different payment type and how to handle those. Another important factor is the ability for a very simple technical integration, e.g. just a URL link to initiate the payment.

IN the target model the ability for this handoff should remain such that the manifest and flows should be able to flow to an origin other than this that first initiated the payment. Whilst the PSP could be considered the merchant in this case, it is important to see that this origin will be aggregating payments for many merchants and consider what security/privacy challenges this may imply.

#Consistent naming convention
The flows as defined today do not have a consistent naming convention for actors/sequences/roles - those elements should be defined in a similar way throughout all flows.

#Payment Settlement
Although the payment settlement is not part of the API as such, the different settlement channels will add entry requirements at the API level. To illustrate this comment, a small example: if the payment is executed through a credit transfer or a direct debit, the API must capture the account details of the payee and the payer, so that the payment may be executed. In today's ecosystem, in most case web merchants are sending their bank account information through the purchase confirmation, as no possibility exists to initiate the payment directly or alternatively, the merchant's PSP could provide a link to the bank interface to execute the payment.
Remark: we should probably document this latter flow as an additional flow (use today in Belgium already).

#Invoice
Should the API cater for the invoicing part of the full web purchase flow ?