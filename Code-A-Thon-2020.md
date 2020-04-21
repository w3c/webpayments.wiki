The Web Payments WG had to cancel its 1-2 April 2020 code-a-thon in Dublin. We propose below to hold a virtual code-a-thon **26-28 May 2020**.

**Status**: This is a draft for discussion only. **We have not confirmed the meeting dates.**

# Goal

Our goal is for participants to demonstrate through code that Payment Request, Payment Handler, and related APIs may be used to create compelling checkout experiences for a variety of payment method and authentication flows.

# Participation

* People from the Web Payments and Web Authentication Working Groups are invited to participate
* The WPWG co-Chairs and Team Contact may invite additional guests

# Agenda

All times below are US Pacific (UTC).

* 26 May: 9am (4pm) - 11am (6pm) : Ideation 
  * As a way to help participants self-organize into topics of interest, participants will suggest topics via short lightning talks (3-5 minutes).
* 27 May: 9am (4pm) - 11am (6pm) : Progress, challenges, questions
* 28 May: 9am (4pm) - 11am (6pm) : 
  * Question: should this be the "final" session and involve reports? Should it just be a check-in session and 'final' reports are delivered by email or in another synchronous setting (e.g., a fourth day, or at the next WPWG call)?
# Logistics

* We expect to use video conferencing for the scheduled agenda sessions.
* One main event channel on IRC will support our 2-hour synchronous discussion.
* Participants will use separate channels for ongoing communication. Participants can synchronize (e.g., via videoconferencing) as the need arises.
* Participants may use any channels they want, but public logs of technical discussion are expected

# Initial Topic Ideas for Ideation

* Airbnb: integrate card on file into PR API UX
* Airbnb: use PR API for account creation
* Chrome: payment app selector user interface in the browser. In other words, the sheet is reduced to a selector.
* Chrome: Preferred payment handler.
* Chrome: Minimal UX payment handler
* Chrome: Payment handler that installs another payment handler or hands execution to another payment handler.
* Chrome: How to store authentication results for future reference from a payment handler (and/or embedded iframe). For example, some identity information stored in indexDB.
* Ian: ShowCheckoutButtons. Addresses privacy issues; let's user select a payment handler first, before merchant calls PR API. Merchants could control color palette of the selector (or other customizations such as the name of the primary action button).
* Chrome: Show UX when the merchant calls PR API (like microphone icon used to show that mic is active). Click on the icon to set the default payment handler for the site.
* Chrome: New consent / awareness behaviors based on privacy analysis.
* Chrome: Clarify for user status when payment handler window is open (e.g., things a web page cannot do such as blur the browser top nav bar).
* STET: Open banking API flow (cf diagrams)	   
* Payment handler updates instrument information in the background.   
* Payment handler unregisters itself once payment instrument is no longer available.
* Secure Remote Commerce
* Bill Pay
* Making donations easier
* Mobile money

# Preparation Calendar

30 April: Discuss with WPWG. Start outreach to participants.
14 May: Detailed description available
26-28 May: Code-a-thon

# Resources

* What can we learn from [Covid-19 Global Hackathon](https://covid-global-hackathon.devpost.com/)?