# 23-24 March 2017 in Chicago, IL (USA)

* Minutes: [23 March](https://www.w3.org/2017/03/23-wpwg-minutes), [24 March](https://www.w3.org/2017/03/24-wpwg-minutes)
* [Registration](https://www.w3.org/2002/09/wbs/83744/wpwg-201703/) is open until early March 2017.
* Where [1871](https://1871.com/) (within Chicago's "Merchandise Mart")
* Organized the week before [IETF 98 in Chicago](https://www.ietf.org/meeting/98/). See their [hotel list](https://www.ietf.org/meeting/98/hotel.html) for examples of hotels; W3C does not have a special rate.
* See also the [IG FTF meeting on 22 March](https://www.w3.org/Payments/IG/wiki/Main_Page/FTF_Mar2017)
* [Announced 15 Dec 2016](https://lists.w3.org/Archives/Public/public-payments-wg/2016Dec/0042.html)

# Logistics

* The meeting will run from 8:30-5pm each day. 
* There will be a WG dinner the evening of 23 March (starting at 6:30pm)
* Contact Ian for remote participation information

#  Agenda (times are local)
## Day 1
* 08:30-09:00 Welcome, administrivia, introductions (NickTR)
* 09:00-10:30 Update from [Payment Request API](https://w3c.github.io/browser-payment-api/) editors (Zach). ([Zach slides](http://www.w3.org/2017/Talks/ij_apps_201703/zk-prapi-20170323.pdf))
    * Progress
    * [Issues](https://github.com/w3c/browser-payment-api/milestone/8). [VAT collection (PR 409)](https://github.com/w3c/browser-payment-api/pull/409)
    * Discussion about PR API, [Payment Method Identifiers](https://w3c.github.io/webpayments-method-identifiers/), [Basic Card](https://w3c.github.io/webpayments-methods-card/)
* 10:30-11:00 Coffee
* 11:00-12:30 Update from Payment Request API implementers (Roy and Rouslan) ([Rouslan slides](http://www.w3.org/2017/Talks/rs-demo-20170323.pdf))
* 12:30-13:30 Lunch
* 13:30-14:30 Demos. Facebook (Stoyan Stefanov). Worldpay (NickTR) Microsoft (Molly and Matt), Alibaba (Max), [Gemalto?](https://github.com/pjbazin/wpwg-demo) (Pascal)
* 14:30-15:00 EMVCO update (NickTR). PCI/DSS update (Ian)
* 15:00-15:30 Coffee break
* 15:30-16:30 [Payment Handler Specification](https://w3c.github.io/webpayments-payment-apps-api/) update from the Editors (AdamR) ([Adam slides](http://www.w3.org/2017/Talks/ij_apps_201703/adamr-20170323.pdf))
* 16:30-17:00 Session summary and contingency (AdrianHB)
* 17:00-18:30 Break
* 18:30-late  Dinner

## Day 2
* 08:30-09:00 Welcome, administrivia, agenda bash (NickTR)
* 09:00-10:30 [Payment Handler Specification](https://w3c.github.io/webpayments-payment-apps-api/) issue discussion (Ian) ([Ian slides](https://www.w3.org/2017/Talks/ij_apps_201703/ij-apps-wpwg-201703.pdf))
* 10:30-11:00 Coffee
* 11:00-11:30 Updated [Basic Credit Transfer Payment](http://w3c.github.io/webpayments-methods-credit-transfer-direct-debit/) specification from the editors and discussion (Vincent) ([Vincent slides](http://www.w3.org/2017/Talks/credittransfer-201703.pdf))
* 11:30-12:00 Updated [Tokenized Card Payment](https://w3c.github.io/webpayments/proposals/tokenized_cards.html) specification from the editors and discussion (Roy)
  * [last4 issue 211](https://github.com/w3c/webpayments/issues/211)
* 12:00-12:30 Updated [Payment Method Manifest](https://github.com/zkoch/zkoch.github.io/blob/master/pmi-v2.md) specification and identifiers (Dapeng) ([Max slides](https://www.w3.org/2017/Talks/manifest-201703.pdf))
  * [Question about relation to PR API matching](https://github.com/w3c/browser-payment-api/issues/464#issuecomment-287751848)
  * Recommend payment apps for trusted payment methods
* 12:30-13:30 Lunch
* 13:30-15:00 Advancing the specifications (NickTR)
    * This is preparation for issuing a call for consensus shortly after the FTF meeting to advance Payment Request API, Payment Method Identifiers, Basic Card to Candidate Recommendation
    * Similarly, for advancing Payment App API, Tokenization, and Credit Transfer to FPWD
    * [Presentation on requirements for CR](http://www.w3.org/2017/Talks/ij_cr_20170324/ij_cr_20170324.pdf) (Ian)
    * Mention [test suite](https://w3c-test.org/payment-request/) and resources (IJ)
* 15:00-15:30 Coffee break
* 15:30-16:00 [Merchant adoption strategy](https://github.com/w3c/webpayments/wiki/Adoption2017) task force report (Ian). ([Ian slides](http://www.w3.org/2017/Talks/ij_adoption_201703/adoption-201703.pdf) and [FAQ](https://github.com/w3c/payment-request-info/wiki/FAQ))
* 16:00-17:00  Communications plan if decision to go to CR. Next call (next week or break?) Next steps for the Working Group: Next FTF (e.g., Paris in July)? TPAC 2017. [Charter](http://www.w3.org/Payments/WG/charter-201510.html) renewal plan? Any other operations adjustments?  (NickTR)


# Agenda Notes
* Advancing specs to CR (and relation to payment app FPWD).
  * See [PR API Editors' suggestions](https://lists.w3.org/Archives/Public/public-payments-wg/2017Feb/0045.html)
  * [Question about paymentRequestId](https://github.com/w3c/browser-payment-api/pull/413#discussion_r102351152)
  * Zach: "the first half of the first day plus some wiggle room in the afternoon should be enough time for us"
* Demos
  * Volunteers? Ripple (integrating payment app with interledger). Facebook? Worldpay? Microsoft?
  *  Payment apps?
* We expect to have updated anti-trust guidance to read at the start of the meeting.
* Updated Credit Transfer Spec
* Updated Tokenization Spec
* Updated payment apps API
  * Impact on PR API? (1) Filters/capabilities (2) recommended apps
* Progress on payment method manifest
* W3C and EMVCo (e.g., update from EMVCo meeting that will have just happened)
* Next FTF meeting in mid 2017?
* Merchant adoption task force deliverables
* Charter expires 31 December; start considering charter updates; extension

# Guests
* Mathieu Perreault
* Dick Hardt
* Guy Berg. And maybe Todd Albers
* Mike McCarthy, Manash Bhattacharjee
* Nat Sakimura
* Jeff Jaffe
* Marcos Caceres
* Stoyan Stefanov
* Matt Pisut
* Cyril Vignet