Before authors can submit, the chairs must do the basic configuration of the event: topics, tracks (with dates and files), the e-mail templates and, optionally, a submission form. All of it is done in the chair area of the event (open the event from **Events I'm chairing**). The **Checklist** page (_Event > Checklist_) lists these tasks in the **Submission phase**.

## Step by step

1. [Define the topics](#1-define-the-topics): _Event > Topics_.
2. [Create the tracks](#2-create-the-tracks-and-their-files): _Submissions > Tracks_.
3. [Adjust the e-mail templates](#3-adjust-the-e-mail-templates): _Emails > Email templates_.
4. [Create the submission form](#4-create-the-submission-form-optional) (optional): _Submissions > Submission form_.
5. Follow the [publication controls](#author-registration-copyright-and-presentation) if the event needs them: _Publication > Publication controls_.

## 1. Define the topics

Open _Event > Topics_ (page "Event topics").

* **New topic** creates a main topic and **New sub-topic** creates a topic under it. You can add several topics at once, separated by `;`. Use **Reorder** to change the order.
* **Copy topics from another event** (or **Import from another event** when the list is empty) inherits the topics of a previous event: choose the event, mark the topics (**Mark all** helps) and click **Add topics to event**.
* **Require between ... and ...** sets the minimum and the maximum number of topics each submission must have (0 as maximum means no limit).
* Click **Save topics** to save.

TPC members (reviewers) can select their topics of interest. The topics of interest define which papers a reviewer can bid for and feed the [assignment suggestion algorithm](TPC-Chair-Additional-Information).

![Event topics page](images/manual/event-topics.png#themed "Event topics")

## 2. Create the tracks and their files

A **track** groups the papers of an event according to some criterion. An event can have several tracks: for example, a main track, a poster track, a demo track or a workshop track. Open _Submissions > Tracks_ and click **Add** (or the pencil icon to edit a track). Each track has these parts.

**Registration**

Field | What it does
----- | ------------
Track title | The name of the track.
Make public at | When the track becomes visible to authors (shown as "Visible starting at" in the list of tracks).
Registration deadline | The limit to register submissions. After it, authors can still edit the information of a submission (not its files) only if its status is one of those marked in **Submission edit**.

**Submission edit and withdrawal.** In _Submission edit_ you choose in which statuses (_Draft_, _Submitted_, _Accepted_, _Rejected_) authors can still edit the submission information after the registration deadline. In _Submission withdrawal_ you choose in which statuses authors can withdraw a submission, and whether they can withdraw it while it is being reviewed (status Draft or Submitted).

**Submission files.** Each track has one or more **track files**: the files the authors must upload (for example, the paper for review and, later, the camera-ready version). Click **Add track file** and set:

Field | What it does
----- | ------------
File Name, Description | What the author sees when uploading.
File formats | Allowed formats (PDF, DOC, HTML, among others).
Template URL | A link to the template authors should follow.
Maximum pages number | 0 means no limit. For page-counted formats you can also allow the file to exceed the limit.
Maximum file size | In MB; 0 means no limit.
Make public at | When the file becomes visible to authors.
Upload deadline | The deadline to upload this file.
Required upload | Whether the author must upload it.
Visible to | Reviewer and/or Session chair.
Use experimental SBC template | Marks the file as required to follow the SBC template.

You can add as many track files as you want (for example, one for the regular submission and another for the camera-ready version) or delete them with **Delete track file**. Click **Save** to save the track and its files. JEMS also checks the deadline, size and file type on the server when the author uploads.

If the event is connected to the Dataverse, the track also has a **Dataverse subcollection** and each track file an **Integrate** option; see [Additional Information](TPC-Chair-Additional-Information).

![List of the tracks of the event](images/manual/tracks-list.png#themed "Event tracks")
![Track settings: registration dates, submission rules and track files](images/manual/track-settings.png#themed "Track settings and files")

## 3. Adjust the e-mail templates

Open _Emails > Email templates_. The page lists all the templates of the event (for example, _On submission create_, _On submission change_, _On submission withdraw_, _On missing manuscript_ and _On upload problem_ in this phase). Click a template to open its editor.

* The template comes with a default text. Edit the **Subject** and the **Message**; type `{{` to open the list of available fields, and use the preview to see the final e-mail.
* In **Email copy to** you can add users to the copy list. The chairs of the event are added automatically.
* **Import templates** copies templates from another event.

The Checklist suggests reviewing at least _Email for submission uploaded_, _Email for submission withdrawn_ and _Email for submission change_.

![List of e-mail templates](images/manual/email-templates.png#themed "E-mail templates")
![E-mail template editor](images/manual/email-template-editor.png#themed "Template editor (On submission create)")

## 4. Create the submission form (optional)

Open _Submissions > Submission form_ to collect additional information about each submission. The form can be imported from another event or created from scratch. Questions can be of three types: **checkbox**, **radio** or **text**, and each one can be **required** and/or **hidden to the author**. Click **Save form** when you finish.

If someone has already answered the form, editing or deleting a question erases the answers to it; JEMS warns you first.

The authors fill in this form in the **Extra items** step of the submission.

![Preview of the submission form](images/manual/submission-form.png#themed "Submission form")

## How authors submit

When the track is open, an author opens the event page and submits to the track. The submission steps are **Authors**, **Initial info**, **Topics** and, when the event has a submission form, **Extra items**; the submission is created in the **Draft** status and becomes **Submitted** automatically when all the required track files are uploaded. If the track is closed (or not open yet), the page says so and shows the date. See the [Authors](Authors) guide for the author's view.

## Withdrawing submissions

* **Authors** withdraw their own submission (button **Withdraw submission**, with an optional reason) as long as the track rules allow it. A withdrawn submission leaves the review process, but its data is not deleted. The template _On submission withdraw_ is used to notify.
* **Chairs** can select submissions in the Submissions list and use **Withdraw submissions**. Withdrawn submissions do not receive reviewers and cannot advance in a multi-round event.

## Author registration, copyright and presentation

Open _Publication > Publication controls_ to track, for each submission, items needed to publish. The page has the sections **General**, **Author registration**, **Copyright transfer** and **Presentation (no-show)**, plus **Additional custom publication control** (your own controls, with who can view and who can edit each one):

Control | What it tracks
------- | --------------
Author registration | Whether the submission is covered by an author registration in the event. You paste the list of covered submission IDs, one per row.
Copyright transfer | Whether the authors transferred the copyright. Choose the **Electronic copyright transfer form**: **None**, **IEEE Copyright Form (eCF)** (authors must sign the electronic IEEE form) or **SBC**. You can also paste the list of IDs whose copyright was already transferred.
Presentation (no-show) | Whether each submission was presented by its authors or was a no-show. It is set on the submission page (_Not set_, _Presented_ or _No-show_); session chairs also see the submissions that are still pending a presentation status.

The results appear in _Publication > Publication status_ and as columns of the Submissions list (**Registration**, **Copyright transfer**, **No-show**, **IEEE Copyright**).

Next phase: **[Paper Review](Paper-Review)**
