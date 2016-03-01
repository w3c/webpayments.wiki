A group of members (co-ordinated by @mattsaxon) has taken on the action of documenting the real-life payment flows for different methods of payment.

## Objectives
* Verify whether and how the proposals support flows in use in real life
* Identify any enhancements to the proposed flows or API to meet real life needs

## Approach
* Identify a set of payments flow types that should be modelled
* Document the real-life flows currently in use in the wild 
* Map these flows to proposed future flows for each of the 2 current WG proposals and to ISO 20022 flows and identity key pieces of data that must be passed to achieve a robust payment transaction (including support for subsequent settlement/disputes etc.)
* Initiate process to submit these flows and messages to ISO 20022
* Evaluate the resultant flows and provide recommendation/feedback to the WG

## Meetings
15:00 UTC for 1 hour every 2 weeks. Contact mailing list for invite.

## Mailing List
public-webpayments-flows@w3.org

The Archive is here
https://lists.w3.org/Archives/Public/public-webpayments-flows/

Where you can set-up a subscription

## Flows to be analysed

Note: Our "prioritized" flows are those that were submitted by Working Group participants by 7 January 2016.

Flow Name | Author(s) | Reviewed By | Reviewed Against Specification|
----------|-----------|-------------|-------------------------------|
[Legacy Card](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/Card/MerchantHosted-CardPayment-Current.pml) | Matt Saxon | Manu Sporny | Web Payments CG Browser API (Manu Sporny)|
[Card with 3DS](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/Card/MerchantHosted-CardPaymentwith3DS-Current.pml) | Matt Saxon | Ian Jacobs ||
[JIT Tokenised Card](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/Card/MerchantHosted-CardPaymentwithTokenisation-Current.pml) | Matt Saxon | Manu Sporny | Web Payments CG Browser API (Manu Sporny) |
[SEPA Credit Transfer](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/CreditTransfer/WebInitiatedSEPACreditTransfer-Current.pml) | Cyril Vignet & Matt Saxon | Manu Sporny | Web Payments CG Browser API (Manu Sporny) |
[SEPA Credit Transfer via Merchant PISP](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/CreditTransfer/PISP_under_PSD2_SCT_Flows_Merchant_PISP.pml) | Fred Meignien | Matt Saxon | |
[SEPA Credit Transfer via Shopper PISP](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/CreditTransfer/PISP_under_PSD2_SCT_Flows_Shopper_PISP.pml) | Fred Meignien | | |
[Masterpass](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/AlternativePayment/MasterPassStandardCheckout-Current.pml) |Laurent Castillo |||
[Realtime Payment](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/RealTime/RealTimePayments.pml)| Vincent Kuntz |||
[PSP Hosted Payment](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/Card/PSPHosted-CardPayment-Current.pml) | Matt Saxon | Vincent Kuntz||
[Bank Supplied Wallet](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/AlternativePayment/BankMobileWalletsCheckout.pml) | Laurent Castillo | Vincent Kuntz ||
[SEPA Direct Debit] (http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/DirectDebit/SDD-One-Off-e-Mandate.pml) | Fred Meignien | Vincent Kuntz ||
[Bitcoin Basic](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/Bitcoin/Basic-Bitcoin-Transfer.pml) | Adrian Hope-Bailie | Vincent Kuntz ||
[Bitcoin Payment Protocol](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/Bitcoin/Bitcoin-Payment-Protocol-(BIP70).pml) | Adrian Hope-Bailie | Vincent Kuntz ||
[PayPal Standard] (http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/PayPal/PayPal-Current.pml) | Matt Saxon ||| 
[PayPal Intermediated](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/PayPal/MerchantPSPIntermediated-PayPal-Current.pml) | Matt Saxon | Dave Longley & Vincent Kuntz ||
[AliPay](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/AliPay/AliPay-Current.pml) | Zephyr |||
[Apple Pay Native](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/ApplePay/ApplePay-Native-Current.pml) | Matt Saxon | Laurent Castillo ||
[SamsungPay Init](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/SamsungPay/SamsungPayInit.pml) | mountie |||
[SamsungPay Use](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/SamsungPay/SamsungPayUse.pml) | mountie |||
[Escrow Payment - Customer Protection case](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/mountielee/webpayments/patch-1/PaymentFlows/Escrow/CustomerProtect.pml) | mountie |||
[Cross Border Credit Transfer](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/CrossBorder/CrossBorderCreditTransferWithForeignCurrency.pml) | Vincent Kuntz |||
[General Redirect](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/AlternativePayment/MerchantPSPIntermediated-GenericRedirectPayment-Current.pml) | Matt Saxon |||
[Interledger Protocol](http://www.plantuml.com/plantuml/proxy?fmt=svg&src=https://raw.githubusercontent.com/w3c/webpayments/gh-pages/PaymentFlows/ILP/Interledger-UniversalMode.pml) | Adrian Hope-Bailie |||

## Tools
* [GitHub for storage](https://github.com/w3c/webpayments/tree/gh-pages/PaymentFlows)
* PlantUML for documentation of flows, mostly as [sequence diagrams](http://plantuml.com/sequence.html)
There are a number of ways of viewing/authoring PlantUML (see [downloads page](http://plantuml.com/download.html)).
* The files can be rendered directly in a browser with no extensions using a proxy service with the URL format as follows http://www.plantuml.com/plantuml/proxy?fmt=svg&src=[sourcefile]: extension of the PlantUML proxy for SVG output, courtesy of Shane McCarron
* Also a [Chrome extension](https://chrome.google.com/webstore/detail/plantuml-viewer/legbfeljfbjgfifnkmpoajgpgejojooj) is available. This allows you when using Chrome to view a GitHub file to view the diagrams by simply clicking on the ‘Raw’ button For viewing local files, you will need to enable that in the extension (paste this link into Chrome <chrome://extensions/> and tick ‘allow access to file URLs’)
* If you have problems with using local tools for authoring (e.g. corporate policy), there is also a [Web interface](http://plantuml.com/plantuml) to author diagrams.

## Working Group Review team
Once the flows have been internally reviewed by the Task Force they will be reviewed by the Working Group

The volunteers so far are;

Manu - Credit Card

Nick - PSP, General Redirect, BitCoin

Ian - 3DS

AdrianHB - 3DS

Dave Longley - PayPal


Manu and Matt are working towards an approach for how these review will be formally completed.

##Working Glossary

W3C Web Payments Term | Common Terms  |  ISO 20022 definition
-----------------------------------|------------------------|-----------------------------
Payee | Merchant | Acceptor, Creditor
Payee PSP | Gateway | Acquirer, Intermediary
Payer | Shopper, Consumer, User | Cardholder, Debtor
Payer PSP | Wallet | Issuer, Intermediary