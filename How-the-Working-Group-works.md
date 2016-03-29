## Purpose
The purpose of this page is to lay out how a view of how we will work as a working group. At time of writing this remains a proposal to be discussed, edited and agreed. In particular, it seeks to explain how a Working Group participant can most effectively contribute to the Web Payments work.

## GitHub repositories

In a departure from the Web Payments Interest Group's working practices, the consensus at the face to face meeting in Sapporo was to try to manage most of the working group's activities through interactions in [Github](https://www.github.com). 

### Working with GitHub

There are a [number](https://help.github.com/) [of](http://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1) [guides](https://guides.github.com/) to using GitHub. A good primer can be found in this [write-up](https://www.w3.org/2006/tools/wiki/Github) by Leonie Watson. The basic idea is to [clone](https://help.github.com/articles/cloning-a-repository/) repositories that you want to review, and to [fork](https://help.github.com/articles/fork-a-repo/) repositories where you would like to contribute. 

The main repository of the working group can be found at 

+ <https://github.com/w3c/webpayments> 

This repository does not hold any specifications as these will each be put into their own repository. The main repository is used to house any artifacts of the group that are being used to perform it's work. Also, since GitHub provides an issue list and wiki for each repository the issue list and wiki on the main repo are being used by the group as it's main wiki and meta-issues list. (i.e. Any issues, actions, proposals, questions that are raised for discussion or record but are not tied to a spec that the group is working on are logged here)

Currently, several proposals are being incubated as candidate specifications that need to be assessed. The following repositories are therefore of interest to working group members and GitHub issue discussion is automatically reflected to the mailing list: 

+ <https://github.com/WICG/web-payments-browser-api>
+ <https://github.com/WICG/paymentrequest>
+ <https://github.com/web-payments/web-payments-messaging/>
+ <https://github.com/web-payments/web-payments-http-api>

### GitHub to Mailing List automagic

The [charter](http://www.w3.org/Payments/WG/charter-201510.html#communication) of the working group is clear that the group primarily conducts its work on the public mailing list public-payments-wg@w3.org. This allows modern tooling like GitHub to be used be to be inclusive of members who may not be able to access those tools, there is now a bot [GitHub user](https://github.com/webpayments/) with the email address [github-w3c-webpayments-wg@w3.org](mailto:github-w3c-webpayments-wg@w3.org). That email account is subscribed to the WG mailing list and is also subscribed to all GitHub issue notifications on the repos of interest and anything else the group deems appropriate as time goes on. 

When that account receives mails from GitHub it forwards them to the mailing list.

If a new issue is logged or a comment is added to an existing issue then a mail will be sent to the mailing list
Anyone replying to mails on the mailing list related to issues will see their replies posted against the GitHub issue.

_We still recommend that members of the WG post their comments and issues directly on GitHub if possible as this has the least chance of creating SPAM, messing with formatting or sending out duplicate messages._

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

From [Chair email about issue markers](https://lists.w3.org/Archives/Public/public-payments-wg/2016Mar/0170.html):

* When an issue is relevant to a specification and there is no  proposal in the specification, we will include an issue marker.
* When an issue is relevant to a specification and there is corresponding text in the specification, we will include an issue marker only for the purpose of drawing attention to a specific part of the text. We will not include an issue marker using general text with a comments or question about potential alternatives. (Discussion should continue on the GitHub issues list until there are concrete proposals.)
* When an issue is not relevant to a specification, we will not  include an issue marker in that specification.
* Whether or not an issue is relevant to a specification, when there are concerns that the topic is out of scope for the Working Group, we will not include an issue marker in a specification until the Working Group has made a decision on the scope. This is to reduce the breadth of organizations' patent policy reviews until there is a decision from the Working Group.

## Wiki and wiki changes 
Where a quick note or knowledge article is needed, it may be easiest to simply create a new page in [this wiki](https://github.com/w3c/webpayments/wiki/)

GitHub does not send email notifications of wiki changes but it is possible to track changes to the wiki by following this ATOM feed:  
https://github.com/w3c/webpayments/wiki.atom

You can also see a history of the Wiki (and compare revisions) here:  
https://github.com/w3c/webpayments/wiki/_history

Significant changes to the wiki should be announced to the mailing list.

## Mailing list
The public mailing list is for:
* meeting announcements and notification of administrivia like agendas and minutes
* things not yet in GitHub
* announcements of new things in GitHub
* reflecting issues raised in GitHub
* communications with the outside world who are not yet familiar with our policies