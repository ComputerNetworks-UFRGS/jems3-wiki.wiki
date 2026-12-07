Every event in JEMS3 starts with a **request**. A JEMS administrator (superuser) reviews the request and, once it is approved, the event is created and its chairs can start configuring it.

## Requesting a new event

1. In the side menu, open **Events I'm chairing** and click **Request new event**.
2. On the **Request event creation** page, fill in the sections below. Fields marked with an asterisk (\*) are required.
3. Click **Send request**.

Section | What to fill in
------- | ---------------
Identity | Event title, acronym, year and the **Event page identifier**: the last part of the event address in JEMS3.
Location | City, state, country and time zone.
Dates | **Begin at**, **End at** and **Make public at** (when the event starts to be listed publicly). You can also choose a **Parent event**, if the new event is part of a larger one.
Review process | **Single round** (the usual process) or **Multiple rounds** (for example, peer review followed by a meta-review). See [Multi-Round Review](Multi-Round-Review). It is only a request: the administrator can confirm or change it.
Dataverse | Optional. Ask to use the SBC Dataverse to deposit the artifacts of the accepted papers. It is only a request: the administration decides when approving the event.
TPC chairs | The people who will chair the event. Search users by name, e-mail or ID; you can reorder the chairs by drag and drop.

![Request event creation form](images/manual/event-request-form.png#themed "Request event creation")

Your request is listed under **Pending Requests** in **Events I'm chairing** until it is answered. You receive an e-mail when the request is accepted or rejected.

## Approving a request (superuser)

Requests are listed in _Admin > Event requests_. When the administrator opens one, a three-step wizard appears:

1. **Event**: review (and, if needed, correct) the data, the review process and the Dataverse request.
2. **TPC chairs**: review the list of chairs.
3. **Summary**: check everything and click **Accept** (the question is "Do you want to approve/create this event?"), or **Decline** the request.

The administrator can also create an event directly, without a request. Only the superuser can change the review process of an event after it has been approved (see _Event > Information > Extra features_ below).

## After the approval

The event appears in **Events I'm chairing**. Open it and start with the **Checklist**; the next step is the [Paper Submission phase](Paper-Submission).

![Events I'm chairing, with the event card and a pending request](images/manual/events-chairing-list.png#themed "Events I'm chairing")

## Event information

The event data can be edited at any time in _Event > Information_ (page "Event information"). The page has these sections:

Section | Content
------- | -------
Identity, Location, Dates | The same data of the request. **Make public at** defines when the event starts to be listed.
Private event | A selector in the Dates section. A **private event** is never listed publicly (it does not appear in the public event list), even after the **Make public at** date. Events are always created as public: only the chairs can make an event private, here.
Description | The text shown on the event page.
Hierarchy | The **Parent event** and the list of sub-events (you can download the sub-events list).
Dataverse | Appears only when the administration enabled the Dataverse for the event. See [Additional Information](TPC-Chair-Additional-Information).
Audit | When the event was created and last updated.
Extra features | **Visible only to the superuser.** Turns on the bulk uploads (users/authors, submissions and review assignments) and selects the review process (**Single round** or **Multiple rounds**).

The **Event card previews** at the bottom of the page show how the event looks on the JEMS3 landing page and at the top of the event page. The tracks shown in the card are managed in _Submissions > Tracks_.

![Event information page](images/manual/event-information.png#themed "Event information")

## The event dashboard

_Event > Dashboard_ is the first page of the chair area. It shows numbers (submissions, reviews, TPC members) and charts, such as submissions by status, topic and country, reviews by status, and committee members by number of reviews and by invitation status.

* Click **Edit dashboards** to customize it: add charts from the **Components for dashboards** panel, resize or remove each chart, and create, rename or delete dashboards (each dashboard is a tab). Click **Exit edit mode** when you finish.

![Event dashboard](images/manual/event-dashboard.png#themed "Event dashboard")
