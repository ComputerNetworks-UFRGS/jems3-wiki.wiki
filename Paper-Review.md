This page describes how to prepare and run the review of the papers: configure the review, build the review form, form the TPC, assign the reviews and follow the progress. All pages are in the chair area of the event, in the **Reviews** group of the side menu unless stated otherwise.

> Does your event have more than one review stage (for example, peer review followed by a meta-review)? See **[Multi-Round Review](Multi-Round-Review)**. The steps below describe the standard single-round process, which is also round 1 of a multi-round event.

## Overview of the steps

Step | Where | What you do
---- | ----- | -----------
1\. Configure the review | _Reviews > Configuration_ | Deadline, visibility, anonymity, bid, rebuttal, discussion, number of reviews, conflicts.
2\. Build the review form | _Reviews > Review form_ | Questions, scales and weights.
3\. Adjust the e-mail templates | _Emails > Email templates_ | Invitations, reminders and notifications of the review phase.
4\. Form the TPC | _Reviews > People_ (or _Event > People_) | Add or invite the TPC members.
5\. Bids | _Reviews > Configuration_ | Let the TPC members say which papers they want to review.
6\. Assign the reviews | _Reviews > Assignment suggestions_ | Generate, adjust and confirm the assignments.
7\. Notify the reviewers | _Reviews > Notify reviewers_ | Send the invitations, reminders and late notices.
8\. Follow the progress | _Reviews > Status per submission_ and _Status per reviewer_ | Check who is late and who still needs reviewers.

The **Checklist** (_Event > Checklist_) has these tasks in its **Review phase**.

## 1. Configure the review

Open _Reviews > Configuration_ (page "Review configuration"). The settings are organized in sections. Click **Save changes** when you finish.

Section | What it controls
------- | ----------------
Basic settings | **Double blind**: author names are not visible to the reviewers.
Review due date | The **default date review is due**. **Extend due date for all reviews** applies a new (later) date to all the reviews of the event; only dates earlier than the new one are changed, and it cannot be undone. **Block review after deadline** prevents reviewers from editing after the deadline.
Reviews visible to authors | **Authors can view reviews** and **Authors can view review scores**. Needed if the event has a rebuttal phase.
Reviews visible to reviewers | **Own**, **Own + assigned** (the reviews the member assigned to others) or **All**.
Show reviewers' identity to | **Own + assigned** or **All**: who can see the names of the other reviewers of a paper. When a chair is among the authors of a paper and a TPC member delegates its review to someone else, the identity of that reviewer is hidden from the chairs.
Similarity check | Turns on the similarity check with a Docoloc account. See [Additional Information](TPC-Chair-Additional-Information).
Bid | **Enable bid period**, with start and end dates, and **TPC members can bid submissions with status 'PENDING'**. See [5. Bids](#5-bids).
Rebuttal | **Enable and show rebuttal**, with start and end dates. See [Rebuttal and Discussion Phase](Rebuttal-and-Discussion-Phase).
Discussion messages | **Enable discussion messages**, with start and end dates.
Review allocation limits | The **number of reviews required for each paper**, and whether TPC members can assign submissions to **external reviewers** (people who are not in the TPC).
Review conflict detection | JEMS calculates the **span** of a paper: the difference between the highest and the lowest score it received. A large span means disagreement. Define **span limit A** and **span limit B**: a span below A means agreement, between A and B means conflict, and above B means serious conflict.

![Review configuration page](images/manual/review-settings.png#themed "Review configuration")

## 2. Build the review form

Open _Reviews > Review form_ and click **Edit** (the page shows a preview of the form). You can add, change or remove questions, or import the questions of another event. Questions have one of three types: **checkbox**, **radio** (single choice) or **text**. Each question has a **short label**, used as a column title in the tables.

![Preview of the review form](images/manual/review-form.png#themed "Review form")
![Editing a question of the review form](images/manual/review-form-editor.png#themed "Editing a question of the review form")

For checkbox and radio questions you must define two parameters: the **Weight** and the **Global weight**. The sum of all the weights must be either 1 or 0, and so must the sum of all the global weights (otherwise JEMS refuses to save). These weights are used to calculate the average and the global (weighted) average of a paper, which can be used to rank the papers. In the Submissions list they appear as **Avg.** and **WAvg.**; here the second one is called GAvg. They are calculated as follows:

* Average (Avg) = sum(average(i))/N, where i: {1..N}, and N is the number of reviews of the paper
* Global Average (GAvg) = sum(average(i)\*weight(i))/sum(weight(i)), where i: {1..N}, and N is the number of reviews of the paper

The average and weight of the i'th review are given by:

* average(i) = sum(score(j)/max_score \* weight_question(j) \* 10), where j: {1..M}, and M is the number of questions that have a score in review i
* weight(i) = sum(score(j)/max_score \* global_weight_question(j)), where j: {1..M}, and M is the number of questions that have a score in review i

The variables weight_question(j) and global_weight_question(j) are defined in the review form for each question.

**Example.** Suppose the review form has 3 questions configured as follows:

Number | Question | Scores | Weight | Global Weight
------ | -------- | ------ | ------ | -------------
1\. | ORIGINALITY | 1-5 | 0.5 | 0.0
2\. | RECOMMENDATION | 1-5 | 0.5 | 0.0
3\. | CONFIDENCE | 1-5 | 0.0 | 1.0

And the reviews are filled as follows:

Questions | 1 | 2 | 3
--------- | - | - | -
Reviewer 1 | 4 | 4 | 3
Reviewer 2 | 5 | 5 | 5
Reviewer 3 | 5 | 5 | 5

The average and weight of each review is calculated by:

* average(1) = (4/5 \* 0.5 + 4/5 \* 0.5 + 3/5 \* 0.0) \* 10 = 8
* average(2) = (5/5 \* 0.5 + 5/5 \* 0.5 + 5/5 \* 0.0) \* 10 = 10
* average(3) = (5/5 \* 0.5 + 5/5 \* 0.5 + 5/5 \* 0.0) \* 10 = 10
* weight(1) = (4/5 \* 0.0 + 4/5 \* 0.0 + 3/5 \* 1.0) = 0.6
* weight(2) = (5/5 \* 0.0 + 5/5 \* 0.0 + 5/5 \* 1.0) = 1.0
* weight(3) = (5/5 \* 0.0 + 5/5 \* 0.0 + 5/5 \* 1.0) = 1.0

Review | Average | Weight
------ | ------- | ------
1 | 8 | 0.6
2 | 10 | 1.0
3 | 10 | 1.0

Therefore,

* Avg = (8 + 10 + 10) / 3 = 9.33
* GAvg = (8 \* 0.6 + 10 \* 1.0 + 10 \* 1.0) / (0.6 + 1.0 + 1.0) = 9.53

In the example, Reviewer 1 gave the lowest score but this review has the lowest influence in the Global Average of the paper, because the score of question 3 (Confidence) is lower than that of the other two reviewers.

Click **Save form** to save the changes. If reviews were already filled in, deleting a question or choice erases the corresponding answers; JEMS asks for confirmation first.

## 3. Adjust the e-mail templates

Open _Emails > Email templates_ and review the templates of the review phase. The Checklist lists them: review invitation (_On review assigned to reviewer_), confirmed and declined invitations, review created, completed and changed, reminder (_On review remind_), late review (_On review late_), the delegation e-mails, the TPC invitation (_On tpc member invitation_) and its acceptance, and the e-mail asking the TPC to bid. See [Paper Submission](Paper-Submission) for how the template editor works.

![Editor of the review invitation e-mail template](images/manual/email-template-review-invitation.png#themed "Editing the review invitation template")

## 4. Form the TPC

Open _Reviews > People_ (the same page as _Event > People_). It has these tabs: **TPC members**, **TPC invitees**, **Declined invitations**, **TPC chairs** and **Publication chairs**.

![Tabs of the People page](images/manual/people-tabs.png#themed "Tabs of the People page")

There are two ways to bring someone to the TPC:

* **Add directly**: use **Add TPC member** (_Add member to TPC directly, without sending an invitation_). Search users already registered in JEMS or create a new one. You can then use **Send notification** to tell them (_On tpc member added_).
* **Invite**: use **Add to invitation list** (the **TPC invitees** tab), set the **deadline to accept the TPC invitation**, select the people and click **Send invitation** (_On tpc member invitation_). The person accepts or declines by the link in the e-mail; the chairs can also accept or decline on behalf of the invitee, and **Resend email** sends it again.

Other useful actions:

* **Import members from another event** (members or invitees).
* In the **TPC members** tab, each row shows the number of **bids**, the topics defined (you can edit them with the pencil icon) and the **TPC group** of the member. Select several rows to **Assign to group**, **Send notification**, **Remove** or **Copy**. See _TPC groups_ in [Additional Information](TPC-Chair-Additional-Information).
* **Download** exports the e-mail list or an Excel spreadsheet.
* Members with a not yet activated account are marked, with a button to resend the activation e-mail.

![TPC members tab](images/manual/people-tpc-members.png#themed "TPC members")
![TPC invitees tab](images/manual/people-tpc-invitees.png#themed "TPC invitation list")

## 5. Bids

A **bid** is a TPC member saying that he or she wants to review a paper. In _Reviews > Configuration > Bid_, turn on **Enable bid period** and set its start and end. Then ask the members to bid (the Checklist has the task _Send email for paper review bidding process_, using _Emails > Send email_). Members also define their topics of interest and their conflicts of interest. Bids, topics and conflicts feed the assignment suggestions.

## 6. Assign the reviews

Open _Reviews > Assignment suggestions_. The page is a guided flow in four steps:

1. **Scope**: how many submissions need reviewers, with filters by track and by submission group.
2. **Reviewers**: the TPC members that can receive reviews, with their workload, bids and topics. Filter by TPC group.
3. **Strategy**: choose **Fair bid satisfaction** (the default) or **Highest affinity first**, and the affinity factors in **Advanced settings**. Click **Generate suggestions**.
4. **Review & assign**: check the indicators and, for each submission, change the suggested reviewers if you want. Set the **review deadline** and click **Assign N reviews**.

Only submissions with status **Submitted** (and not withdrawn) receive suggestions. Submissions that already have enough reviews are not touched, and assigned reviews appear locked. A link on the page opens the **Classic page** with the full suggestion matrix. The rules used by the algorithms are explained in [Additional Information](TPC-Chair-Additional-Information). The review process is also described in the chapter [Multi-Round Review](Multi-Round-Review), which shows the screens of this flow in detail.

A reviewer can also be assigned **one by one**, from the **Reviews** section of the submission page. This is the only way to assign reviewers who are **not** TPC members (when external reviewers are allowed).

![Guided assignment, step 1: Scope](images/manual/assign-guided-scope.png#themed "Assignment suggestions, step 1: Scope")
![Guided assignment, step 2: Reviewers](images/manual/assign-guided-reviewers.png#themed "Assignment suggestions, step 2: Reviewers")
![Guided assignment, step 3: Strategy](images/manual/assign-guided-strategy.png#themed "Assignment suggestions, step 3: Strategy")
![Guided assignment, step 4: Review and assign](images/manual/assign-guided-review.png#themed "Assignment suggestions, step 4: Review & assign")

## 7. Notify the reviewers

Once the reviews are assigned, the reviewers must be notified. Open _Reviews > Notify reviewers_. The page has three tabs, each one using an e-mail template:

Tab | Who receives it | Template
--- | --------------- | --------
Send review invitation | Reviewers who were assigned but not yet notified. | _On review assigned to reviewer_
Notify pending reviews | Reviewers with unfinished reviews within the deadline. | _On review remind_
Notify late reviews | Reviewers with unfinished reviews after the deadline. | _On review late_

Select the reviewers and click **Notify reviewers**. A preview ("Example notification") shows the e-mail, with a link to edit the templates. Reviewers who received a delegated review of a paper written (or co-written) by a TPC chair are shown as "Anonymous reviewer". In a multi-round event the page has a round selector.

![Notify reviewers page](images/manual/notify-reviewers.png#themed "Notify reviewers")

## 8. Follow the progress

* **Status per submission** shows, for each paper, how many reviews it has, in which state, and who is doing them.
* **Status per reviewer** shows the workload and progress of each reviewer. Use it to find who is late.

![Status per submission report](images/manual/review-status-per-submission.png#themed "Status per submission")

When the reviews are done, go on to the [Rebuttal and Discussion Phase](Rebuttal-and-Discussion-Phase) (if your event has one) or to the [Selection Phase](Selection-Phase).
