# ISO20022 Relevant Definitions

[This file](https://github.com/w3c/webpayments/blob/gh-pages/BusinessModelDefinitions_October2015_W3C_Highlights.xlsx) contains an extract of ISO 20022 definitions that are relevant in the context of the W3C Web Payment WG.

The original ISO 20022 definitions are located [here](https://www.iso20022.org/business_model.page). The extract is built in part from roles found in [Payments Business Model](https://www.iso20022.org/documents/Business_Model/Business_Model_Payments.zip) and [Cards Business Model](https://www.iso20022.org/documents/Business_Model/Business_Model_Cards.zip).

# Mapping diagrams names vs ISO20022

Proposed naming convention: W3C or Colloquial name [ISO 20022 definition(s)].

##Bank Mobile Wallet

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) PSP | Merchant's PSP [CreditorRole, IntermediaryAgentRole]
Payee (Merchant) Web Site | Merchant's Web Site [CreditorRole]
Browser | User Agent [N/A, DebtorRole?]
Payer (Shopper) | User [DebtorRole]
Bank Mobile Wallet | Mobile Wallet [DebtorAgentRole]
Bank Wallet Server | Wallet Server [DebtorAgentRole]

##MasterPass

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) PSP | Merchant's PSP [CreditorRole, IntermediaryAgentRole]
Payee (Merchant) Site | Merchant's Web Site [CreditorRole]
Payer (Shopper) User Agent | User Agent [N/A, DebtorRole?]
MasterPass Server | MasterPass Server [IntermediaryAgentRole]
Payer (Shopper) MasterPass Partner Hosted Wallet | MasterPass Wallet [IntermediaryAgentRole, DebtorAgentRole]

##Merchant PSP Intermediated

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) PSP | Merchant's PSP [CreditorRole, IntermediaryAgentRole]
Payee (Merchant) Site | Merchant's Web Site [CreditorRole]
Payer (Shopper) Browser | User Agent [N/A, DebtorRole?]
Payer (Shopper) PSP | User's PSP [DebtorRole, IntermediaryAgentRole]

##ApplePay

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) PSP | 
Payee (Merchant) Server | 
Payee (Merchant) Application | 
Payer (Shopper) | 
Apple Pay Agent (SDK/Wallet/Payment Sheet) | 
Apple Pay Servers | 
Apple Pay Secure Element | 

##Basic Bitcoin Transfer

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee | 
Payee Bitcoin Node | 
Payer Bitcoin Node | 
Payer | 

##BIP70 (Bitcoin Payment Protocol)

W3C Diagram Name | Proposed Name
---------------- | -------------
Invoice Database | 
Payee Website | 
Bitcoin Network | 
Payer Wallet | 
Payer (Browser) | 

##Merchant Hosted Card Payment

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) PSP | 
Payee (Merchant) Site | 
Payer (Shopper) Browser | 
Browser Form Filler | 
Payer (Shopper) PSP Wallet [aka Issuer Wallet] | 

##Merchant Hosted Card Payment with 3DS

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) PSP | 
Payee (Merchant) Site | 
Payer (Shopper) Browser | 
Browser Form Filler | 
Payer (Shopper) PSP Wallet [aka Issuer Wallet] | 
Issuer Website | 

##Merchant Hosted Card Payment with PSP Tokenisation

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) PSP | 
Payee (Merchant) Site | 
Payer (Shopper) Browser | 
Browser Form Filler | 
Payer (Shopper) PSP Wallet [aka Issuer Wallet] | 

##PSP Hosted Card Payment

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) PSP | 
Payee (Merchant) Site | 
Payer (Shopper) Browser | 
Browser Form Filler | 
Payer (Shopper) PSP Wallet [aka Issuer Wallet] | 

##All Credit Transfer (but Web Initiated)

W3C Diagram Name | Proposed Name
---------------- | -------------
Bank_A | 
Alice | 
Bob | 
Bank_B | 

##Web Initiated SEPA Credit Transfer

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) Bank | 
Payee (Merchant) PSP | 
Payee (Merchant) Site | 
Payer (Shopper) Browser | 
Payer (Shopper) Bank | 

##Cross Border Credit Transfer

W3C Diagram Name | Proposed Name
---------------- | -------------
Debtor (Payer) | 
Debtor Agent (Instructing Agent) | 
Instructing Reimbursement Agent | 
Instructed Reimbursement Agent | 
CreditorAgent (Instructed Agent) | 

##SDD Direct Debit

W3C Diagram Name | Proposed Name
---------------- | -------------
Customer Debtor (Payer) | 
Debtor  Browser | 
Creditor Website | 
Merchant Creditor (Payee) | 
Routing Service Provider | 
Creditor Bank | 
Clearing & Settlement Mechanism | 
Validation Service Provider | 
Debtor Bank | 
Creditor (Payee) | 

##Escrow Customer Protect

W3C Diagram Name | Proposed Name
---------------- | -------------
User Agent | 
Merchant | 
PSP | 

##Inter Ledger Protocol

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee Website | 
Payee PSP | 
ConnectorN <<Connector>> | 
LedgerN1 <<Ledger>> | 
ConnectorN1 <<Connector>> | 
LedgerN2 <<Ledger>> | 
Connector3 <<Connector>> | 
Ledger2 <<Ledger>> | 
Connector2 <<Connector>> | 
Ledger1 <<Ledger>> | 
Connector1 <<Connector>> | 
Payer PSP | 
Payer (Browser) | 

##Merchant PSP Intermediated PayPal

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) PSP | 
Payee (Merchant) Site | 
Payer (Shopper) Browser | 
Payer (Shopper) PSP (PayPal) | 

##PayPal Current

W3C Diagram Name | Proposed Name
---------------- | -------------
Payee (Merchant) Site | 
Payer (Shopper) Browser | 
Payer (Shopper) PSP (PayPal) | 

##Real Time Payment

W3C Diagram Name | Proposed Name
---------------- | -------------
Debtor | 
DebtorAgent | 
RealTimeSettlementService | 
CreditorAgent | 
Creditor | 

##Samsung Pay Init

W3C Diagram Name | Proposed Name
---------------- | -------------
User | 
SamsungPay App | 
SamsungPay Server | 
Card Issuer | 
Bank | 

##Samsung Pay Use

W3C Diagram Name | Proposed Name
---------------- | -------------
User | 
SamsungPay App | 
SamsungPay Server | 
Store / POS | 
Card Issuer | 
