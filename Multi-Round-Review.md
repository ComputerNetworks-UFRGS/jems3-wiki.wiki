In a **single-round** event (the default, and the way JEMS always worked), all reviewers evaluate all submissions at once and the chair decides at the end. In a **multi-round** event, the review happens in stages. For example:

Round | Who reviews | What happens
----- | ----------- | ------------
1\. Peer review | TPC members | All submissions are reviewed.
2\. Meta-review | A smaller group (e.g., "Area chairs") | Only the submissions that the chair **advanced** are consolidated and receive a recommendation.

Each round has **its own**:

* name (English and, optionally, Portuguese);
* review form (questions and scales);
* group of reviewers (and, if you want, reviewers who are not TPC members);
* deadline, number of reviews per submission, and visibility rules;
* discussion and rebuttal periods.

Events that do **not** turn this mode on keep working exactly as before: no round selectors, no "Round" column, no new pages.

**Terms used in this page**

Term | Meaning
---- | -------
Round | A review stage, with status _Draft_, _Open_ or _Closed_.
Advance | The chair's decision that a submission goes on to the next round.
Does not advance | The decision that a submission stops at that round.
R1, R2... | Badge with the round order, used in tables.
Average of averages | The overall average of a submission in a multi-round event: the mean of the averages of each round.

## Who can do what

Action | Chair | Superuser | TPC member / reviewer | Author
------ | :---: | :-------: | :-------------------: | :----:
Request an event (choosing the review process) | yes | yes | yes | yes
Approve the request and confirm/change the review process | | yes | |
Turn multi-round on or off in an existing event | | yes | |
Create, configure, open, close and reopen rounds | yes | yes | |
Decide who advances | yes | yes | |
Send a round's result to the authors | yes | yes | |
Review in the round they were assigned to | | | yes |
See the reviews of a round released by the chair | | | | yes

The superuser has **all chair permissions** in every event.

## Turning multi-round on

### When requesting an event

In **Request event creation**, the **Review process** section offers two options: **Single round** and **Multiple rounds**.

![Event request page with the Review process section and Multiple rounds selected](images/multi-round/01-request-event.png#themed "Event request: choosing Multiple rounds")

The request is only an intention: the superuser who approves it can confirm or change the choice.

### Approving a request (superuser)

Requests are listed in **Event requests**. Each card shows the requested review process.

![Event requests list with the card of the request and the line Review process: Multiple rounds](images/multi-round/02-event-requests.png#themed "Pending event requests")

When you open a request, the wizard has three steps: **Event**, **TPC Chairs** and **Summary**. In the first one, the **Review process** section comes filled in with the request and can be changed.

![Approval wizard, Event step, with the Review process section](images/multi-round/03-approve-event.png#themed "Approval, Event step")

In the **Summary** step, check the data (including the **Review process** line) and click **Accept**. After a final confirmation, the event is created in the chosen mode, already with **round 1**.

![Approval wizard, Summary step](images/multi-round/03b-approve-summary.png#themed "Approval, Summary step")

![Final confirmation dialog of the approval](images/multi-round/03c-approve-confirm.png#themed "Approval: final confirmation")

### In an event that already exists

Only the **superuser** sees this control, in **Event settings > Extra features**:

![Extra features section with the Review process selector](images/multi-round/08-extra-features-review-process.png#themed "Extra features: Review process")

* **One round**: the traditional mode.
* **Multiple rounds**: the chair gets the **Review rounds** page.

Every event, even an old one, already has **round 1**, with the reviews, the form and the rules it had before. Turning the mode on does not delete or move anything.

## The Review rounds page

Go to _Reviews > Rounds_. This is the control panel of the process.

A new event has only round 1, open, and the **Add round** button:

![Review rounds page of a new event, with only round 1](images/multi-round/04b-rounds-new-event.png#themed "A new event: only round 1")

With two rounds, the timeline shows the status and the number of reviews of each one:

![Review rounds page with round 2 open](images/multi-round/05-rounds-round2-open.png#themed "Review rounds, with round 2 open")

**The timeline.** At the top, each round is a card with its badge, name, status (_Draft_, _Open_ or _Closed_) and total of reviews. Click a card to work on that round. **Add round** creates the next one.

**The seven steps.** Each round has a panel with seven steps. Each one shows its state (done or pending) and a shortcut:

Step | What it shows | Shortcut
---- | ------------- | --------
1\. Form | Whether the round uses its own form or still uses round 1's form. | _View form_
2\. Who reviews | The TPC groups that review (or the whole TPC). | _Choose groups_
3\. Deadlines and rules | The review deadline. | _Configure round_
4\. Assign reviewers | How many submissions already have the required reviews. | _Suggest and assign_
5\. Progress | Whether the round is open and how many reviews are done. | _Status per submission_
6\. Advance submissions | Choose which submissions go to the next round. In the last round, the final decision is made in "Notify authors". | _Choose submissions_
7\. Round result (optional) | Send the completed reviews of the round to the authors. | _Send result_ and _Notify authors_

![Step 4, Assign reviewers, shows how many submissions already have the required reviews](images/multi-round/37-rounds-step-assign.png#themed "Step 4: Assign reviewers")

![Closed round 1 with its steps](images/multi-round/04-rounds-round1-closed.png#themed "A closed round")

Below the steps, set the round **name** (English is required; Portuguese is optional) and **who reviews in this round**: choose the _TPC groups_ that can receive reviews. With no group, the **whole TPC** is eligible. The **Outside the TPC** chip also allows people who have no committee or chair role in the event (for example, a guest invited for the meta-review).

## Creating the next round

Click **New round**. The wizard has two steps: **Starting point** and **Confirm**.

![New round dialog with the options Blank round and the Peer review to Meta-review template](images/multi-round/06-new-round-dialog.png#themed "New round: starting point")

Option | What it does
------ | ------------
Blank round | Creates a new stage after the last one, with the same settings as it. You then adjust form, reviewers and deadlines.
Peer review to Meta-review (template) | Creates the second phase already prepared: a **consolidated opinion and recommendation** form (accept, accept with reservations, reject); **one review per submission**; reviewers see the opinions and scores of the previous round; discussion enabled; late reviews blocked. After creating it, choose the group that does the meta-review (e.g., _Area chairs_). Everything stays editable.

The template is only available while the event has **a single round**. With two or more rounds, use "Blank round".

![Confirm step of the template, with the list of what the meta-review comes prepared with](images/multi-round/06b-new-round-template.png#themed "New round: confirming the template")

The new round starts as a **Draft**: it does not receive assignments or reviews until it is opened.

**Dates are not copied.** The new round copies the settings of the previous one but not its dates (review deadline, reminders, bid, discussion and rebuttal), because they have already passed. Step 3 asks you to _Set the review deadline_; set the dates before opening the round.

## Configuring a round

In **Configure round** (step 3), the **Review settings** page opens, with the **Configuring** selector at the top (one tab per round) and the **Manage rounds** link.

![Review settings page for the Meta-review round](images/multi-round/07-round-settings.png#themed "Review settings of a round")

The page has two blocks: **Settings of "round"** (tagged _This round_) apply only to the chosen round, and **Event settings** (tagged _Event-wide_) apply to all rounds (for example, double blind and who sees the reviewer's name).

Section | What it is for
------- | --------------
Review deadline | The round's deadline. _Extend the deadline for all reviews in this round_ applies the new date to all of them. A checkbox allows late reviews after the deadline and after the round is closed.
Review allocation limits | How many reviews each submission needs and whether the TPC can assign external reviewers.
Which reviews can authors see? | Whether authors see the reviews and scores of this round.
Reviews seen by reviewers | _Own_, _Own + Assigned_ or _All_.
Previous rounds | Whether reviewers of this round see the reviews and the discussion of previous rounds, whether scores and statistics are included, and whether someone who already reviewed the submission can review it again.
Bid, Rebuttal, Discussion messages | The period of each activity, per round.
Review conflict detection | Span limits A and B (difference between scores) used to highlight disagreement.

The **review form** of each round is edited in step 1 (_View form_). A new round uses round 1's form until you create its own.

## Assigning reviewers to a round

There are two ways: **many at once**, with the guided assignment, or **one by one**, on the submission page.

### Guided assignment

Go to _Reviews > Assignment Suggestions_, or use step **4. Assign reviewers** on the Review rounds page (it opens the flow already in that round). Only an open round can receive assignments. The page guides the chair in four steps.

![Guided assignment, step 1: submissions in the round, how many need reviewers, coverage by track](images/multi-round/32-assign-scope.png#themed "Guided assignment, step 1: Scope")

**Step 1, Scope.** How many submissions are in the round (in round 2, the ones that advanced), how many still need reviewers, open slots, already covered, and withdrawn (they never receive reviewers), with coverage and filters by track and submission group.

![Guided assignment, step 2: reviewers of the round with workload, bids and topics](images/multi-round/33-assign-reviewers.png#themed "Guided assignment, step 2: Reviewers")

**Step 2, Reviewers.** The members of the round's groups (or the whole TPC), with their workload in this round and in total, bids, topics, and whether they reviewed the submission in the previous round. Include or exclude members, filter by TPC group, and choose the policy for **who reviewed the submission in the previous round**: neutral (default), prefer (continuity) or avoid (fresh look).

![Guided assignment, step 3: algorithm cards and signals used](images/multi-round/34-assign-strategy.png#themed "Guided assignment, step 3: Strategy")

**Step 3, Strategy.** _Fair bid satisfaction_ (default) or _Highest affinity first_, the signals used (bids, topic affinity, previous round, balanced workload) and, in _Advanced settings_, the affinity factors. **Generate suggestions** takes a fraction of a second.

![Guided assignment, step 4: indicators, list per submission with editable reviewers and the action bar](images/multi-round/35-assign-review.png#themed "Guided assignment, step 4: Review and assign")

**Step 4, Review and assign.** Indicators (new reviews, coverage, open slots, reviews per reviewer, bid satisfaction) and three views:

* **By submission:** locked chips for the reviews already assigned and one chip per new slot. Click a name to pick another reviewer or leave the slot open. Options: show authors, reviewers side by side or stacked, search, and **Excel**.
* **By reviewer:** what each reviewer receives and the workload bar.
* **Affinity matrix:** drawn only when opened.

![Affinity matrix with reviewer names at 45 degrees and row and column highlight](images/multi-round/36-assign-matrix.png#themed "Affinity matrix")

The guided assignment only places **TPC members** (of the round's groups). Reviewers **outside the TPC** are assigned one by one, on the submission page (next section).

Set the **review deadline** in the floating bar and click **Assign N reviews**. Then use **Send invitations** to notify the reviewers of the round. Coming back later is safe: assigned reviews appear locked and count in each reviewer's workload, and new suggestions only fill the missing slots.

### One by one, on the submission page

Assigning on the **submission page** (_Reviews_ section) works as always. The difference is that the system **says which round** the review will go into.

![Submission page with the strip Reviews assigned here go to: Meta-review](images/multi-round/30-submission-chair-view.png#themed "Submission, chair view")

The reviews block has one tab per round, the overall scores, the average of each round and, below, the strip **"Reviews assigned here go to: Meta-review"** with the accepted reviewers and the **Round settings** button.

![Program committee members dialog with the target round strip](images/multi-round/31-assign-committee-members.png#themed "Assigning: Program committee members")

**Who can be assigned**

* With **groups** defined for the round, only members of those groups. TPC members outside the groups are **refused**.
* **Outside the TPC** only enter if the **Outside the TPC** chip is on for the round.
* A round **without groups** accepts the whole TPC.
* Assignment only works for submissions that **take part in the round** (in round 2, the ones that advanced).

## Opening and closing rounds

On the round panel, the button in the upper corner changes with the state:

State | Button | Effect
----- | ------ | ------
Draft | Open round | It starts receiving assignments and reviews; deadline reminders start.
Open | Close round | Reviewers can no longer submit or edit reviews (unless the round accepts late ones); reminders stop.
Closed | Reopen round | The round goes back to receiving assignments and reviews. Not possible once the next round has started.

Rules the system applies:

* Only **one round is open** at a time. If another is open, the system says: _"Another round is open. Close it first."_
* To open a round, **the previous one must be closed**.
* A round that **already has reviews or decisions** cannot be deleted.

## Deciding who advances

When the round ends (or when you already have what you need), decide which submissions go on. There are two paths, with the same dialog: step **6. Advance submissions** of the Review rounds page, or the **submissions list (ranking)**: select the rows and click **Decide advancement**.

![Submissions list with two rows selected and the action bar](images/multi-round/14-ranking-selection.png#themed "Selecting submissions in the ranking")

![Dialog Advance from Peer review to Meta-review](images/multi-round/15-advance-dialog.png#themed "Advance dialog")

* The title says **from which round to which**.
* Filter by status: **All**, **In review**, **Advanced**, **Not advanced**. The summary shows the counts.
* The table shows, for each submission, the **completed reviews** (e.g., 2/2), **Avg.**, **Span** and the current **status**.
* Use **Select all visible** or tick row by row.
* The **Decision note** (optional) is recorded together, for example: _average above 3.5 in peer review_.
* **Advance to "Meta-review"** takes the selected ones to the next round; **Does not advance** records that they stop there.

**Important points**

* You can decide **in parts** and **change your mind**: a decision can be undone as long as **nothing has been done in the next round** (no review assigned there).
* In the **last round** there is nowhere to advance: the final decision goes through **Notify authors**.
* Submissions that **do not take part** in the source round are ignored (the dialog says how many).
* **Withdrawn submissions do not advance.** They show the _Withdrawn_ badge, cannot be selected and do not count as _In review_.
* The **Round** column of the ranking shows _R2 · In review_, _R1 · Not advanced_, etc.

## The submissions list (ranking) per round

Go to _Submissions > Submissions list_. In a multi-round event the table gains:

![Ranking with the Round column, a scores table per round and average columns per round](images/multi-round/10-ranking-by-round.png#themed "Ranking in a multi-round event")

* **Round** column: which round the submission is in and the decision.
* Under **Individual scores**: **one table per round**, with the badge, round name, reviewers, scores of each field, **Avg.** and **Weight**, and an **Avg.** line in the footer.
* **Avg.**, **WAvg.** (weighted average) and **Span** columns **per round** (badges R1, R2...), plus the **overall** columns (average of the averages of each round).

The columns button opens the menu with the groups _Submission_, _Authors_, _Event_, _Reviews and scores_ and _Other_.

![Ranking columns menu](images/multi-round/11-ranking-columns-menu.png#themed "Columns menu")

The **Scores per round...** item opens a dialog where each round has its card, with two independent choices: **Columns in the table** (which averages appear as that round's column) and **Fields in the breakdown** (which form fields appear in the individual scores table).

![Scores per round dialog](images/multi-round/12-ranking-scores-per-round-dialog.png#themed "Scores per round")

This changes **only what is displayed**: averages and span still use **all fields** of the form. The choice is **saved per event**.

**Round** is also a multiple-choice filter, like status. Choosing a round shows the submissions that **take part** in it (round 1 includes all; the others, the ones that advanced).

![Ranking filters with Round](images/multi-round/13-ranking-filters.png#themed "Filters")

**How averages are computed**

* The **per-round** columns use only the reviews **of that round**.
* The **overall** columns are the **average of the averages** of each round in which the submission has reviews.
* In a single-round event nothing changes.

### Exporting

In the ranking, the **three-dots** menu has **Download as HTML page** and **Download as Excel spreadsheet**. The selection bar has **Copy**. Exports **mirror what is on screen**: HTML and Copy include one table per round; Excel is in **long format** (one row per review) with one block per round, using **all fields** of that round's form, and average formulas in the footer of each block.

![Ranking three-dots menu](images/multi-round/17-ranking-export-menu.png#themed "Export menu")

## Reports and reminders

The **Reviews** and **Notify reviewers** reports have a **round selector** at the top. By default they open on the **active round**; choose another or **All rounds**. The choice goes in the URL (`?round=`).

**Status per submission** shows how many reviews each submission has, where they stand and who does them: indicators (need reviewers, fully reviewed, completed, late), a bar by review status, and a table with one dot per required review (full = completed, ring = in progress, dashed = no reviewer yet) and the reviewers as chips. In submissions that still need reviewers, the **person +** icon opens the guided assignment in the same round.

![Status per submission report](images/multi-round/20-report-status-by-submission.png#themed "Status per submission")

**Status per reviewer** shows each reviewer's workload, progress and pace, with filters and **Copy e-mails** (for example, only the late ones).

![Status per reviewer report](images/multi-round/21-report-status-by-reviewer.png#themed "Status per reviewer")

**Notify reviewers** has three tabs (invitation, pending reviews, late reviews) that send **only for the chosen round**. Automatic reminders follow the deadline and interval of each round.

![Notify reviewers page with the round selector](images/multi-round/22-notify-reviewers.png#themed "Notify reviewers")

## Communicating with the authors

There are **two different notices**. Do not mix them up.

### Round result (optional)

Sends the authors **the completed reviews of that round**. Use it when you want to give partial feedback (for example, after peer review) **without** communicating the final decision. Open it from step 7 of the Review rounds page (**Send result**), or **Notify result** in the ranking action bar (after selecting the submissions).

![Notify round result dialog with round selector, submission list and e-mail preview](images/multi-round/16-notify-round-result-dialog.png#themed "Notify round result")

* Choose the **round** at the top.
* Only submissions **with at least one completed review** in the round are included; the others are disabled.
* The **e-mail preview** is the real, formatted one, for the submission in focus.
* **Also release the scores to the authors**: unchecked, authors see **only the texts** of the reviews; checked, they also see the **scores**.
* Sending **releases the round to the authors**. **Attention:** the reviews of the round become visible to the authors of **all** its submissions, not only the selected ones.

The e-mail uses the template **"On round result notification"**, editable in **Emails > Email templates**.

![Email template editor for the round result](images/multi-round/23-email-template-round-result.png#themed "Email template: round result")

Variables of this template: `{{round_name}}` (round name, in Portuguese when there is one), `{{round_name_en}}`, `{{round_deadline}}`, `{{round_deadline_PT_BR}}` and `{{all_reviews}}` (the completed reviews of the round), besides the usual ones (`{{user_full_name}}`, `{{submission_title}}`, `{{event_name}}`, `{{link_submission_page}}`...).

### Notify authors (final decision)

It is the notice at the **end of the process**, in _Submissions > Notify authors_. The round result **never replaces it**.

### What the author sees

The author only sees the reviews of a round **after it is released** (by the round result or by the setting _Authors can see reviews_). Once released, the submission page shows, per round, the name, how many reviews are complete, the status and the averages (if scores were released). Reviewers appear as anonymous (_Reviewer #1_, _#2_).

![Submission page as seen by the author](images/multi-round/40-author-view.png#themed "Author view")

## Suggested workflow for a two-phase event

**Before opening**

1. Request the event with **Multiple rounds** (or ask the superuser to turn it on in _Extra features_).
2. In **Review rounds**, check round 1's name (for example, _Peer review_).
3. Build round 1's **form** and define **groups** (or the whole TPC) and **deadline**.
4. In **TPC groups**, create the meta-review group (for example, _Area chairs_).

**Round 1**

5. **Open** the round, assign the reviewers and use **Notify reviewers** to send the invitations.
6. Follow along in **Status per submission** and **Status per reviewer**; send reminders.
7. When the deadline passes, **close** the round.
8. In the **ranking**, sort by average, filter, discuss and **Decide advancement**, writing down the criterion.
9. (Optional) Send the **Round result** to the authors.

**Round 2**

10. **New round > Peer review > Meta-review**; adjust the group (turn on **Outside the TPC** if needed) and the deadline.
11. **Open** round 2 and assign reviewers to the submissions that advanced.
12. Follow along and **close** round 2.
13. In the ranking, check the scores **per round** and **overall**; use the exports for the TPC meeting.

**Closing**

14. Record the **final decisions** (submission status) and use **Notify authors**.

## Frequently asked questions

**I do not see the "Review rounds" page.** The event is single-round. Ask the superuser to turn on _Multiple rounds_ in _Event settings > Extra features_.

**I cannot open round 2.** Round 1 must be **closed** and no other round can be open.

**I chose "Advance" by mistake.** Reopen the dialog and mark **Does not advance** for the same submissions. It only works **while there are no reviews assigned in the next round**.

**I cannot assign a reviewer.** Check the round's **groups**: people outside them are refused. For guests from outside the TPC, turn on **Outside the TPC**. The submission must also have **advanced** to the round.

**I cannot delete a round.** Rounds with reviews or decisions cannot be deleted.

**The template "Peer review to Meta-review" is disabled.** It only exists while the event has **a single** round. Use "Blank round".

**The scores table shows few columns.** Open **Scores per round** and use **Show all**. The view is saved per event.

**The author does not see the reviews.** Send the **Round result** (or turn on _Authors can see reviews_ in the round). To show scores, check **Also release the scores to the authors**.

**The event has only one round. Should I worry?** No. Behavior is as usual, with no new selectors or columns.
