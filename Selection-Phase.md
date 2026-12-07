In the last phase the chairs look at the reviews, decide which papers are accepted and rejected, and notify the authors. In JEMS the decision has two separate steps: first you **set the status** of each submission, and only then you **notify the authors**. Authors see nothing until they are notified.

## 1. Look at the papers

Open _Submissions > Submissions list_. It lists all the submissions of the event and is the main tool of this phase.

* **Search** and **Filters** (by status, track, topic, submission group, TPC group and more) narrow the list. Click **Filters** to open them; the chip on the button shows how many are active.
* The **columns** menu chooses what is shown, in the groups _Submission_, _Authors_, _Event_, _Reviews and scores_, _Others_ and _Publication controls_. The scores columns are **Numeric review scores**, **Average review score**, **Span of scores**, **# reviews**, **# discussion messages** and **Rebuttal**.
* Click the header of a score column to sort. The papers with the highest averages are the ones with the best scores from the reviewers: **Avg.** is the plain average and **WAvg.** is the global (weighted) average. Both are calculated from the scores and from the weights of the review form (see [Paper Review](Paper-Review)). The weights of the review form can still be changed after the reviews are complete, but the other items of the form should not.
* The legend at the bottom shows how many submissions there are in each status, and the switch **Color rows based on submission status** paints the rows by status.
* The **Actions** menu (three dots) exports the list: **Download as HTML page** and **Download as Excel spreadsheet**. **Compress and download files** downloads the submitted files. In multiple-round events the list also has the **Round** column; see [Multi-Round Review](Multi-Round-Review).

![Submissions list](images/manual/submissions-list.png#themed "Submissions list")

## 2. Set the status of the submissions

Select the submissions (tick the rows) and use the bar that appears at the bottom, or change the status of one paper directly in its row.

Action | What it does
------ | ------------
Change status | Sets the status of the selected submissions to **Submitted**, **Accepted**, **Rejected** or **Draft**.
Withdraw submissions | Marks them as withdrawn: they leave the review process (their data is not deleted).
Delete submissions | Moves them to _Submissions > Deleted Submissions_.
Check similarity | Only if the similarity check is enabled for the event.
Copy | Copies the selected rows to the clipboard.

A submission starts as **Draft** and becomes **Submitted** automatically as soon as the author uploads all the required track files. **Accepted** and **Rejected** are your decision.

> Changing the status to Accepted or Rejected is **not** shown to the authors until they receive the notification. They keep seeing **Submitted** until then. After being notified, authors can read the comments (reviews) and the final status.

## 3. Notify the authors

1. Open _Submissions > Notify authors_. The page lists the accepted and rejected submissions that are waiting to be notified, with a shortcut to select all accepted or all rejected ones.
2. Select the submissions you want to notify.
3. A preview ("Example notification") shows the e-mail that will be sent. Click the link **Click here to edit the email templates used** to edit it (the templates are _On submission accepted_ and _On submission rejected_, which can include the reviews with `{{all_reviews}}`).
4. Click **Notify authors**.

Would you like a different message for some papers, for example accepted papers and tutorials? Notify them in groups: select the papers of the first group, edit the template, click **Notify authors**, then select the next group, change the template and notify again.

Other notes:

* When the track has files for the final version (for example, the camera-ready), configure them in the track, as described in [Paper Submission](Paper-Submission).
* **Notify pending submissions** (in the **Actions** menu of the Submissions list) e-mails the authors who have not finished their submission (template _On missing manuscript_). It acts on all pending submissions of the event, not only on the selected ones.
* In a multiple-round event, the notification of the **last round** is the final decision. A partial result (the reviews of one round) can be sent before, with **Notify result**, without replacing this step.
* If the event delivers artifacts to the Dataverse when the paper is accepted, notifying the accepted authors is also what sends their artifact. See [Additional Information](TPC-Chair-Additional-Information).

## After the selection

The Checklist (_Event > Checklist_) lists these tasks in its **Selection phase**: _Submission ranking_, the e-mails for accepted and rejected submissions and _Notify authors_. Afterwards, the **Program** and **Publication** groups help to organize the sessions and the proceedings; see [Additional Information](TPC-Chair-Additional-Information).
