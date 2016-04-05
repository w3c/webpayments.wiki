This is documentation of the (evolving) practices of the Web Payments Working Group.

# GitHub

The Working Group manages issues and specifications on GitHub in multiple repositories:
* [General](https://github.com/w3c/webpayments/issues): For general issues and the group's main wiki.
   * Track events from this repo at [public-payments-wg@w3.org](https://lists.w3.org/Archives/Public/public-payments-wg/)
* [Payment Request API](https://github.com/w3c/browser-payment-api/issues): For issues specific to the suite of specifications around Payment Request API
   * Track events from this repo at [public-webpayments-specs@w3.org](https://lists.w3.org/Archives/Public/public-webpayments-specs/)
* [Flows](https://github.com/w3c/webpayments-flows/issues): For flow work.
   * Track events from this repo at [public-webpayments-flows@w3.org](https://lists.w3.org/Archives/Public/public-webpayments-flows/)

To learn more about using GitHub:

* [W3C on GitHub](https://w3c.github.io/)
   * [Slide deck on W3C on GitHub](https://www.w3.org/2016/Talks/0321-github-w3c/)
* [Write-up by Leonie Watson](https://www.w3.org/2006/tools/wiki/Github)
* [GitHub Help](https://help.github.com/) 
* [ReadwriteWeb primer](http://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1)
* [Guides on GitHub](https://guides.github.com/)

# Mailing Lists

* The Working Group's primary mailing list is public-payments-wg@w3.org ([archive](https://lists.w3.org/Archives/Public/public-payments-wg/)).
* The list is used for important communications such as meeting agendas, discussions of topics not yet in GitHub, and calls for consensus around proposals. People may use the list to raise issues, although it is preferred to use GitHub directly.
* The Working Group uses member-payments-wg@w3.org internal administrative matters.
* The Working Group receives public comments on public-payments-wg@w3.org.

# Wiki

* Group participants are invited to create new pages in the [group's main wiki](https://github.com/w3c/webpayments/wiki/). 
   * Track changes on the [wiki atom feed](https://github.com/w3c/webpayments/wiki.atom); see [edit history](https://github.com/w3c/webpayments/wiki/_history).
* When you add a page that you consider important, please announce to public-payments-wg.

# Issue Tracking

@@

## Issue Markers in Specifications

From [Chair email about issue markers](https://lists.w3.org/Archives/Public/public-payments-wg/2016Mar/0170.html):

* When an issue is relevant to a specification and there is no  proposal in the specification, we will include an issue marker.
* When an issue is relevant to a specification and there is corresponding text in the specification, we will include an issue marker only for the purpose of drawing attention to a specific part of the text. We will not include an issue marker using general text with a comments or question about potential alternatives. (Discussion should continue on the GitHub issues list until there are concrete proposals.)
* When an issue is not relevant to a specification, we will not  include an issue marker in that specification.
* Whether or not an issue is relevant to a specification, when there are concerns that the topic is out of scope for the Working Group, we will not include an issue marker in a specification until the Working Group has made a decision on the scope. This is to reduce the breadth of organizations' patent policy reviews until there is a decision from the Working Group.


## Milestones

The group will make extensive use of milestones in GitHub to track issues, PRs, actions etc against both goals and dates.

### Meeting Milestones

A milestone will be created for each meeting and any issues for discussion or actions due for that meeting will be linked to that milestone.

### Goal Milestones

The group will set itself goals regarding delivery of artifacts and where appropriate milestones will be created for these and issues and PRs linked to them.

## Contributing

Group members can contribute directly to specification work or less directly through participation in the discussions pertaining to the group's work.

This process is derived from the guidance of the W3C staff and other groups that are using GitHub effectively.

### Design Discussions and Meta-Issues

Not all work of the group is done directly against a specification. Design principles, theoretical questions and meta-issues arise and are logged in the main issue list.

Labels are used to organize these issues.

#### Actions
Actions can be logged in the issue list and labelled as "action". They should be assigned to whoever is expected to complete the action and if possible tied to a milestone for tracking.

#### Questions
Meta-questions and high-level discussions should be logged in the issues list and labelled as "question". The group will use that thread to discuss the issue and if a member feels they have a proposal that will resolve the issue (and observes support for their ideas in the discussion) they can create a proposal.

#### Proposals
The preferred way to achieve changes to a specification is to propose a concrete change. Where a question has been discussed at length by the group and a member feels they have a proposal that captures the consensus of the group they can log this as an issue and label is "proposal".

The issue should then be assigned to one of the chairs @adrianhopebailie or @mountainhippo who will link the proposal to a meeting milestone and put it on the agenda for that meeting to be put forward, and hopefully resolved, by the group.

### Review Comments

One of the best ways of contributing to the group is to do a review and suggest changes to the documents that the group is working on. Here's how you can do that:

1. Read a Web Payments document. 
1. Fork that repository so that you can work on a local copy. 
1. When you find an issue, make the change and issue a pull request for owner of the document to review the proposed change

The owners of the document will see it and respond to you with changes that they made, requests for clarifications, or rejections and the reason the change request was rejected. 

Alternatively, you can review the document directly on the web interface of GitHub without any cloning or forking, and raise issues directly on the document.

### Document Creation Workflow
1. Documents start out with new submissions to GitHub. New artifacts should be announced on the mailing list. 
2. Reviewers should fork the repository, edit locally and issue pull requests as above.
3. A few weeks before FPWD for the document, it moves into ReSpec format (see Editor Workflow below) 

### Editor Workflow (lifted directly from the WPIG wiki)
1. Use git and checkout the Web Payments WG GitHub repository. 
2. Edit the HTML document (in ReSpec format). 
3. Commit the changes. 
4. Sync the document to W3C Mercurial (Ian and Manu know how to do this) 

### Issue markers in specifications


## Wiki and wiki changes 
Where a quick note or knowledge article is needed, it may be easiest to simply create a new page in [this wiki](https://github.com/w3c/webpayments/wiki/)

GitHub does not send email notifications of wiki changes but it is possible to track changes to the wiki by following this ATOM feed:  
https://github.com/w3c/webpayments/wiki.atom

You can also see a history of the Wiki (and compare revisions) here:  
https://github.com/w3c/webpayments/wiki/_history

Significant changes to the wiki should be announced to the mailing list.