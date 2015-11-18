## Purpose
The purpose of this page is to lay out how a view of how we will work as a working group. At time of writing this remains a proposal to be discussed, edited and agreed. In particular, it seeks to explain how a Working Group participant can most effectively contribute to the Web Payments work.

## Github repositories

In a departure from the Web Payments Interest Group's working practices, the consensus at the face to face meeting in Sapporo was to try to manage most of the working group's activities through interactions in [Github](https://www.github.com). 

### Working with Github

There are a [number](https://help.github.com/) [of](http://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1) [guides](https://guides.github.com/) to using Github. A good primer can be found in this [write-up](https://www.w3.org/2006/tools/wiki/Github) by Leonie Watson. The basic idea is to [watch](https://help.github.com/articles/watching-repositories/) repositories of interest, [clone](https://help.github.com/articles/cloning-a-repository/) repositories that you want to review, and to [fork](https://help.github.com/articles/fork-a-repo/) repositories where you would like to contribute. 

The principal repository of the working group can be found at 

+ <https://github.com/w3c/webpayments> 

Currently, several proposals are being incubated as candidate specifications that need to be assessed. The following repositories are therefore of interest to working group members and we'd recommend that you watch them too: 
+ <https://github.com/WICG/web-payments-browser-api>
+ <https://github.com/WICG/paymentrequest>
+ <https://github.com/web-payments/web-payments-messaging/>
+ <https://github.com/web-payments/web-payments-http-api>

### Github to Mailing List automagic

The [charter](http://www.w3.org/Payments/WG/charter-201510.html#communication) of the working group is clear that the group primarily conducts its work on the public mailing list public-payments-wg@w3.org. This allows modern tooling like Github to be used be to be inclusive of members who may not be able to access those tools, there is now a bot [Github user](https://github.com/webpayments/) with the email address [github-w3c-webpayments-wg@w3.org](mailto:github-w3c-webpayments-wg@w3.org). That email account is subscribed to the WG mailing list and is also subscribed to all Github issue notifications on the repos of interest and anything else the group deems appropriate as time goes on. 

When that account receives mails from Github it forwards them to the mailing list.

If a new issue is logged or a comment is added to an existing issue then a mail will be sent to the mailing list
Anyone replying to mails on the mailing list related to issues will see their replies posted against the Github issue.

We still recommend that members of the WG post their comments and issues directly on Github if possible as this has the least chance of creating
SPAM, messing with formatting or sending out duplicate messages.

## Contributing

### Review Comments

One of the best ways of contributing to the group is to do a review and suggest changes to the documents that the group is working on. Here's how you can do that:

1. Read a Web Payments document. 
1. Fork that repository so that you can work on a local copy. 
1. When you find an issue, make the change and issue a pull request for owner of the document to review the proposed change

The owners of the document will see it and respond to you with changes that they made, requests for clarifications, or rejections and the reason the change request was rejected. 

Alternatively, you can review the document directly on the web interface of Github without any cloning or forking, and raise issues directly on the document.


### Document Creation Workflow
1. Documents start out with new submissions to Github. New artefacts should be announced on the mailing list. 
2. Reviewers should fork the repository, edit locally and issue pull requests as above.
3. A few weeks before FPWD for the document, it moves into ReSpec format (see Editor Workflow below) 

### Editor Workflow (lifted directly from the WPIG wiki)
1. Use git and checkout the Web Payments WG Github repository. 
2. Edit the HTML document (in ReSpec format). 
3. Commit the changes. 
4. Sync the document to W3C Mercurial (Ian and Manu know how to do this) 


## Wiki and wiki changes 
Where a quick note or knowledge article is needed, it may be easiest to simply create a new page in [this wiki](https://github.com/w3c/webpayments/wiki/)

Github does not send email notifications of wiki changes but it is possible to track changes to the wiki by following this ATOM feed:
https://github.com/w3c/webpayments/wiki.atom


## Mailing list
The public mailing list is for:
* meeting announcements and notification of administrivia like agendas and minutes
* things not yet in github
* announcements of new things in github
* reflecting issues raised in github
* communications with the outside world who are not yet familiar with our policies


## Meetings

It is proposed that we model our meeting and minutes policy on those of the Web Payments Interest Group

### Meeting policies

1. All agendas are sent to the group's public list
2. Minutes will initially be in member-only space, giving the IG a chance to review.
3. The >location< of the minutes will be published immediately after the meeting on the public list
    and linked to the Github wiki.
4. The minutes will remain member-only until the next telcon or until 5 business days have elapsed,
    whichever comes first.
5. People can comment on the minutes on email.  Comments should
    (but not must) be limited to the following cases:
        a. Where the commenter has been misquoted or under-quoted.
        b. Where the commenter had said something that was missed in the minutes.
6. On the following telcon, it will still be possible to comment on the minutes, but discussion
     without first having sent email will be frowned on ☹.


### Recurring Meetings
Meeting schedule is discussed on the main page
