This is a draft document with no consensus. It is for discussion purposes. Questions? Ian Jacobs &lt;ij@w3.org&gt;.

# Background

Some aspects of 3-D Secure 2 risk analysis involve device fingerprinting through JavaScript. The Web Payments Working Group has discussed the idea of creating a browser-based API for providing data to authorized parties. This offers an opportunity to improve privacy over the status quo.

# Data Requirements

EMVCo's [3-D Secure 2 specification](https://www.emvco.com/emv-technologies/3d-secure/) defines data requirements in section "B.1 AReq Message Data Elements". 

In the Payment Request ecosystem, some data that would be provided as input to a 3-D Secure 2 flow comes from a variety of sources:

* The merchant via Payment Request API
* The merchant via an extension to Payment Request API (cf the draft [3-D Secure 2 with Payment Request API](file:///Users/ianjacobs/GitHub/3ds/index.html))
* The browser as implementer of Payment Request API (e.g., shipAddrCity)
* The payment method data stored either in the browser or payment handler (e.g., acctNumber)
* 3-D Secure protocol data that is managed by the payment handler (browser or third party).
* Other data (e.g., browserIP, browserUserAgent) typically retrieved through JavaScript calls from a merchant site or via included JavaScript.

# Catalog of Data Sources

In the following sections we organize the AReq Message Data Elements into their different sources (within the Payment Request API ecosystem). This intends to suggest a limited scope for a new browser API that would return some of the data elements to authorized parties.

## Payment Request API

## 3DS Extension to Payment Request API

The following would come from the merchant:

* acquirerBIN
* acquirerMerchantID

## Payment Method Data

## 3-D Secure Data managed by the Payment Handler

* threeDSCompInd
* threeDSRequestorID
* threeDSRequestorName
* threeDSRequestorURL

## Other Data that the Browser Might Provide through An API

## Unsure

* addrMatch

# Privacy and Security Considerations

* The browser may limit access to this API to authorized origins. In the case of the Payment Request API ecosystem, one way to authorize origins is through a Payment Method Manifest.
* The browser must receive user consent before sharing data with these authorized origins. There may be different consent granularities.