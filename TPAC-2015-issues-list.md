## Introduction
At TPAC 2015 this year, we developed a working set of issues that require the attention of the working group. Originally in a [shared google doc](https://docs.google.com/document/d/1yJEba_BCUK0Q1nCaD2sGM4h6HxxxEcT15ruRlvowr7o/edit?usp=sharing), we have moved to this wiki to track the development of solutions and consensus (or otherwise)

## TODO
TODO: link to issues or wiki pages which tackle these issues

## List
* Should the API be available only for [secure contexts](https://w3c.github.io/webappsec-secure-contexts/)?
* Should an API call for registration of payment instruments be supported?
* Should an API call for completion of payment instrument flow be supported?
* How are refunds handled? What about failure flows?
* Are digital signatures a thing that need to be considered in phase 1? or should we push them off to a next phase?
* Does linked data play a role?
* How is discovery of payment instruments handled? If so, how is discovery of payment instruments available to the user performed?
* Choices: browser-only service (only works on one browser), optional browser-sync service (eg. Firefox Sync), WebDHT-based service (truly decentralized preference discovery)
* Is remote storage of payment instruments in scope?
* What is the data format for the messages? 
* Choices: JSON, JSON-LD
* Is HTTPS the basic underlying communication semantics/protocol?
* How do organizations layer additional information in the core messages?
* Choices: JSON + IETF-like registry, JSON-LD + industry-specific vocabularies, handwaving
* How are messages trusted?
* Choices: secure channel between sender and receiver, digital signatures on some messages
* Is there a REST-API based message flow?
* If so, the W3C hasn’t really ever standardized anything like this before
* How is ISO20022 integrated into the flow? Is it? Is it only for backend flows?
* How to handle the case when there are no registered payment instruments?
* How do we deal with the fact that browsers handling the payment implies to the user that the payee website is trusted?
* Need to get terminology clarified with IG to get to consistent language for spec proposals
* Should flows be different for different types of payment instrument (e.g. Knife, fork, Spoon analogy from Brad) as supported in CG proposal? Where would implementation be and what data would influence this decision, where would data come from?
* Do we need to support risk assessment provider somewhere in flows?
* Where is currency matching done if instrument supports different from merchant requesting?
* How might legacy flows be supported if payment instruments not available, do the API deal with it or does this fall outside of scope (question on deployment/transition approach)