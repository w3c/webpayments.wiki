# Status

This is a draft document for discussion about plans from Q4 2019 through 2020.

This document does _not_ include:

*   ongoing discussion of [feature enhancements for after PR API 1.0](https://github.com/w3c/payment-request/wiki#potential-enhancements-after-version-10)

# Goals

1.  Interoperability
2.  Adoption
3.  Rechartering

# 1\. Interoperability Objectives

*   Specifications
    *   Payment Request 1.0 advances to Proposed Recommendation
    *   SRC payment method advances to FPWD
*   Payment Handlers
    *   All major browsers add support for payment handlers (through PH API or other)
*   Security
    *   Web Authentication works for payments use cases

Other considerations:

*   Do we need a 3DS module? Tokenization module?
*   Privacy discussions (3DS and trust tokens) happening in the WPSIG.
*   Do we need to spec JIT installation and skip-the-sheet at a high level for consistent UX?

## Payment Request 1.0 advances to Proposed Recommendation

**Note**: At the [31 October 2019 WPWG teleconference](https://www.w3.org/2019/10/31-wpwg-minutes.html#item03) we discussed delaying the advance to Proposed Recommendation to get more adoption first.

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Webkit update for <a href="https://github.com/w3c/payment-request/issues/813">813</a></td>

<td>Andy Estes</td>

<td></td>

<td>Andy indicated he would work on this mid-September (during TPAC)</td>

</tr>

<tr>

<td>Address <a href="https://github.com/w3c/payment-request/pull/873">pull request 873</a></td>

<td>Chairs/Ian</td>

<td></td>

<td>Cf <a href="https://www.w3.org/2019/09/15-wpwg-minutes.html#item03">TPAC discussion</a></td>

</tr>

<tr>

<td>Request updated test results</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Create accurate implementation report</td>

<td>Ian</td>

<td></td>

<td>Will require hand edits to <a href="https://w3c.github.io/test-results/payment-request/less-than-2.html">less-than-two</a> to remove noise</td>

</tr>

<tr>

<td>Call for Consensus</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Transition Request</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Publication Request</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

</tbody>

</table>

## All major browsers add support for payment handlers (through PH API or other)

<table border="">
<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Work on <a href="https://github.com/adrianhopebailie/modal-window/blob/master/explainer.md">secure modal window</a> proposal</td>

<td>Adrian, Marcos</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Get TAG review of proposal</td>

<td>Rouslan</td>

<td></td>

<td>See <a href="https://github.com/w3ctag/design-reviews/issues/427">TAG issue 472</a></td>

</tr>

<tr>

<td>Get WICG review of proposal</td>

<td>AdrianHB</td>

<td></td>

<td>See <a href="https://discourse.wicg.io/t/proposal-modal-window/3982">discourse thread in WICG</a></td>

</tr>

</table>

## SRC payment method advances to FPWD

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Complete data model definition</td>

<td>Card Payment Security Task Force</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Transform wiki to respec</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Instrument-level display of instruments</td>

<td>Chrome team</td>

<td></td>

<td>This may not require changes to Chrome or the specification. However, a one-instrument-per-ph approach raises issues about how to add a new card and to do just-in-time handler installation</td>

</tr>

<tr>

<td>Delegation of data requests to payment handler</td>

<td>Chrome team</td>

<td></td>

<td>See <a href="https://github.com/sahel-sh/shipping-contact-delegation/blob/master/Explainer.md">delegation explainer</a></td>

</tr>

<tr>

<td>Browser default payment handlers</td>

<td>Chrome team</td>

<td></td>

<td>See <a href="https://www.w3.org/blog/wpwg/2019/05/16/the-next-innovation-in-payment-handler-distribution/">blog post description</a></td>

</tr>

<tr>

<td>Address identity management, multiple authentications</td>

<td>Card Payment Security Task Force</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Solicit EMVCo review</td>

<td>Bastien</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Call for Consensus</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Transition Request</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Publication Request</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

</tbody>

</table>

## Web Authentication works for payments use cases

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Create joint task force with Web Authentication WG regarding TLD+1 and delegation</td>

<td>Tony Nadalin</td>

<td></td>

<td><a href="https://lists.w3.org/Archives/Public/public-webauthn-pay/2019Oct/0000.html">Launched 31 October 2019</a></td>

</tr>

</tbody>

</table>

# 2\. Adoption Objectives

*   Payment Handlers
    *   Major payment service providers experiment with a Payment Handler
    *   <del>Organize a hackathon in the Bay Area (January 2020)</del>. We decided only in Europe for now.
    *   Organize a hackathon in Europe (April 2020)
    *   Publicize payment handler benefits
*   Platforms
    *   Gain support by two more PSP platforms for Payment Request API natively
*   Merchants
    *   Publish adoption trend data
    *   Compile a list of features required for a MVP (POC)
    *   Launch a Merchant Business Group
    *   Create resources for merchants to easily create superior checkout experiences
    *   Socialize these resources and the technology with more merchants
*   Users
    *   Reduce user surprise in the UX

Other ideas:

*   Put in place an incentive program (e.g., a grant) to spur payment handler development.

## Major payment service providers experiments with a Payment Handler

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Sync with major payment service providers</td>

<td>Ian</td>

<td></td>

<td>TPAC follow-up. Secure participation in a hackathon</td>

</tr>

</tbody>

</table>

## Publish adoption trend data

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Seek Google data</td>

<td>Justin Toupin</td>

<td>Mid-October</td>

<td>Action from TPAC 2019. Outcome: no data available yet!</td>

</tr>

<tr>

<td>Seek Stripe data</td>

<td>Jeremy Wagemans</td>

<td></td>

<td>Action from TPAC 2019. Outcome: no data available.</td>

</tr>

</tbody>

</table>

## Compile a list of features required for a MVP (POC)

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Speak with merchants 1-on-1</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

</tbody>

</table>

## Gain support by three more PSP platforms for Payment Request API natively

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Sync with Magento</td>

<td>Justin</td>

<td></td>

<td></td>

</tr>

<td>Sync with Adyen</td>

<td>Ian</td>

<td></td>

<td></td>

</tr>

</tbody>

</table>

## Launch a Merchant Business Group

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Develop Merchant BG Plan</td>

<td>Alan Bird and Ian Jacobs</td>

<td></td>

<td></td>

</tr>

</tbody>

</table>


## Organize a hackathon in Europe (April 2020)

[Scheduled for 1-2 April in Dublin](https://lists.w3.org/Archives/Public/public-payments-wg/2019Nov/0041.html)

Notes on participation:

* Have a UX component (e.g., UX experts and/or ordinary users providing feedback)

Notes on deliverables:

* Merchant requirements (e.g., on browser UX or functionality)
* Demos / videos. These should be shared within companies to help socialize adoption, and see whether the APIs align with business requirements or what would need to change.


<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Develop Hackathon Plan</td>

<td></td>

<td></td>

<td>Alongside FTF meeting in Europe</td>

</tr>

</tbody>

</table>

## Create resources for merchants to easily create superior checkout experiences

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Research what materials would be useful</td>

<td>Merchant Business Group</td>

<td></td>

<td>Note existing documentation on MDN</td>

</tr>

</tbody>

</table>

## Socialize these resources and the technology with more merchants

## Publicize payment handler benefits

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Write a blog post about payment handler benefits</td>

<td>Justin Toupin and Ian</td>

<td>Done 2019-10-29, see <a href="https://www.w3.org/blog/wpwg/2019/10/29/payment-handler-value-proposition/">Payment Handler Value Proposition</a></td>

<td>See discussion at TPAC as starting point</td>

</tr>

</tbody>

</table>

## Reduce user surprise in the UX

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Explore alternatives to the sheet</td>

<td>Adrian Hope-Bailie</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Support alignment between merchant and sheet styles</td>

<td></td>

<td></td>

<td></td>

</tr>

</tbody>

</table>

# 3\. Rechartering Objectives

*   Revise charter

## Revise Charter

<table border="">

<tbody>

<tr>

<th>Action</th>

<th>Owner</th>

<th>Due</th>

<th>Notes</th>

</tr>

<tr>

<td>Create draft</td>

<td>Ian</td>

<td>17 October</td>

<td>Done.</td>

</tr>

<tr>

<td>Get WG review</td>

<td>co-Chairs</td>

<td>14 November</td>

<td>Done.</td>

</tr>

<tr>

<td>Call for Consensus</td>

<td>Ian</td>

<td>Ends 27 November</td>

<td>See [call for consensus](https://lists.w3.org/Archives/Public/public-payments-wg/2019Oct/0021.html) and [decision](https://lists.w3.org/Archives/Public/public-payments-wg/2019Nov/0016.html)</td>

</tr>

<tr>

<td>Get W3M Review</td>

<td>Ian</td>

<td>4 December</td>

<td>Done.</td>

</tr>

<tr>

<td>Get AC Review (with extension)</td>

<td>W3C Communications Team</td>

<td>13 December</td>

<td>[Announced 14 November](https://lists.w3.org/Archives/Public/public-payments-wg/2019Nov/0024.html). Review ends 13 December.</td>

</tr>

</tbody>

</table>