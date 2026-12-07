This page gathers the reports and exports available to the chairs, explains how the reviewer assignment suggestions are calculated, and describes the other chair tools that do not belong to a single phase.

## Reports and exports

Where | What you get
----- | ------------
_Submissions > Submissions list_, **Actions** menu | **Download as HTML page** and **Download as Excel spreadsheet** (the table as filtered and displayed), and **Compress and download files**.
_Submissions > Export submissions_ | The full content of the submissions as a **Single HTML page** (one sheet per submission, in one file) or as a **Local site (.zip)** (one page per submission and an index with search by ID and title). You can filter by status, submission group and TPC group.
_Publication > Download files_ | All the files of all the submissions in a .zip file, filtered by track and track file.
_Publication > Export BibTeX list_ | A BibTeX file of the event with the information registered in the submissions.
_Submissions > Statistics_ | Submissions by topic, by track and by author country, and the status of the submissions.
_Reviews > Status per submission_ and _Status per reviewer_ | The progress of the reviews. See [Paper Review](Paper-Review).
_Reviews > People_ | **Download** the e-mail list or an Excel spreadsheet of the TPC.

## Reviewer assignment suggestions

_Reviews > Assignment suggestions_ suggests which TPC member should review each paper. You choose one of two algorithms; both use the same data and rules, and you can always change the result by hand before confirming. Because ties are broken at random, generating again may give a different result.

### Notation

* _p_: number of submissions in the scope of the assignment (the ones that need reviewers)
* _t_: number of TPC members (reviewers) selected
* _r_: number of reviews required for each paper (_Reviews > Configuration > Review allocation limits_)
* _PT(x)_: list of topics of the x'th paper
* _TT(y)_: list of topics of interest of the y'th TPC member
* _nTT(y)_: list of topics of not interest of the y'th TPC member
* _W(x,y)_: weight (affinity) of the y'th TPC member related to the x'th paper

### Weight

W(x,y) = f1 \* TT'(x,y) - f2 \* nTT'(x,y)

where TT'(x,y) is the number of topics that belong to both PT(x) and TT(y), nTT'(x,y) is the number of topics that belong to both PT(x) and nTT(y), and f1 and f2 are the **increase factor of topics OF interest** and the **decrease factor of topics NOT of interest** (both 1 by default, adjustable in **Advanced settings**).

For example, with the default factors, if PT(x)={'a','k','t','z'}, TT(y)={'a','t'} and nTT(y)={'k'}, then W(x,y) = 2 - 1 = 1.

In a multiple-round event the weight is also increased or decreased by 2 when the member reviewed the paper in the previous round, if you choose to prefer (continuity) or avoid (fresh look) previous reviewers.

### Who can be suggested

A TPC member is never suggested for a paper when:

* the member is one of the authors of the paper;
* the member is in the conflict list of any author of the paper;
* the member already has a review (or an assignment) of the paper, or declined it before;
* in a multiple-round event, the member reviewed it in a previous round and the round does not allow it again.

A review that was deleted or declined does not count as a filled slot. The reviews a member already has count in his or her workload.

### Workload limits

Both algorithms balance the workload with two values:

* mMin = (int) p\*r/t
* mMax = (mMin != p\*r/t) ? (mMin + 1) : mMin

In words: every member should receive about the same number of reviews, mMin or, when the division is not exact, at most mMax.

### Highest affinity first (the JEMS1/JEMS2 default)

It builds a matrix with the TPC members in the columns, the papers in the rows and W in each cell, then goes through the cells from the highest to the lowest weight (ties in random order). It does four passes; in each one, a cell is used only if the paper still needs reviews and the rules above hold, plus:

1. the member **bid** for the paper, and the member has fewer than mMin reviews;
2. like pass 1, but the member has fewer than mMax reviews;
3. like pass 1, but ignoring the bid, so it is based only on the topics of interest;
4. like pass 3, but with the limit mMax.

### Fair bid satisfaction (the JEMS3 default)

The satisfaction of a member is how many of the papers he or she bid for were actually assigned. This algorithm tries to raise the minimum satisfaction, so nobody ends up with none of their bids. It has two phases:

* **A. Bids.** Repeatedly, among the members that still have a bid on a paper that needs reviewers (and are under the limit mMax), it chooses the **neediest** member: the one with the fewest satisfied bids (counting the bids already met in earlier assignments), then the one with the fewest remaining options, then the one with the lowest workload, then at random. For that member it picks, among the bids, the paper that is **hardest to fill** (the one with the fewest other bidders still available), breaking ties by topic affinity.
* **B. Affinity.** Like passes 3 and 4 of the previous algorithm (limit mMin, then mMax), it fills the remaining slots with the highest weights, so that every paper reaches the required number of reviews even without enough bids.

After generating, the page shows the **bid satisfaction** (average and lowest). 100% means that a member received all the bids that fit in his or her workload.

> **Disclaimer.** The algorithms do not guarantee that every submission gets the minimum number of reviews (for example, when few members are eligible). Always check the open slots in the last step before assigning.

## Other chair tools

### TPC groups

A **TPC group** is a named set of TPC members, for example "Area chairs". In _Reviews > People_ (tab **TPC members**) use the **Group** column to choose a group for a member or to create or delete groups. To change many members at once, tick the rows and click **Assign to group** (choose _None_ to clear the group). Groups can be used to filter the TPC members in the assignment suggestions, to choose who reviews in each round of a [multi-round](Multi-Round-Review) event, as an e-mail recipient filter, and as a column and filter of the Submissions list (**TPC group**).

### Submission groups

A **submission group** (called "paper group" in some screens) gathers submissions, for example by theme or by session. In _Submissions > Submissions list_, show the **Submission group** column (menu of columns, group _Submission_) and choose a group for each submission or create a new one. Groups can be used to filter the list, the assignment suggestions, the exports and the e-mail recipients, and are available in the accept/reject e-mail templates as `{{paper_group}}`.

### E-mails

* _Emails > Send email_ sends a message to a group of people: **Authors** (filtered by status, track and submission group) or **Reviewers** (all the TPC, TPC members with pending reviews, reviewers, reviewers with pending reviews or session chairs; filtered by TPC group and submission group), plus other users. You can copy the event chairs or yourself and export the recipient list.
* _Emails > Email status_ lists the e-mails sent by the event, with status (**Sent**, **Pending**, **Rejected**), subject and recipients. You can read a message and **Resend email**.
* _Emails > Email templates_ edits every template of the event; see [Paper Submission](Paper-Submission).

### Program (sessions)

_Program > Calendar view_ organizes the event program: create sessions with title, color, start and end, one or more session chairs, the submissions of each session and who can see the files. _Program > Page view_ shows the program as a page. Session chairs have their own guide: [Session Chair](Session-Chair).

### Publication

The **Publication** group has _Publication controls_ (author registration, copyright transfer, presentation, custom controls), _Publication status_, _Proceedings_ (steps: ISBN/ISSN, Content, Track file, SOL sections, Indexes, Preview and Generate), _Download files_ and _Export BibTeX list_. See [Paper Submission](Paper-Submission) and the [Publication Chair](Publication-Chair) guide.

### Certificates

_Submissions > Certificate template_ is an editor of the presentation certificate: add text boxes (type `{{` to insert variables such as the title and authors), pictures and a background, preview it with sample data, download a test PDF, and import or export the template (.zip or .json). Once the event has a template, the **Issue certificate** button of the submission page is enabled (only for submission statuses that allow it).

### Deleted submissions

_Submissions > Deleted Submissions_ lists the submissions that were deleted from the Submissions list (action **Delete submissions**).

### Similarity check (Docoloc)

In _Reviews > Configuration_, the section **Enable similarity check using a Docoloc account** takes the event's Docoloc username and password. After that, in the Submissions list, select submissions and use **Check similarity**; the **Similarity check** column and the result dialog show the similarity percentage and the report URL. The check is refused when the file was already sent, has an invalid type, the Docoloc login fails or the report is not ready yet.

### Dataverse (artifact delivery)

Events can deposit the artifact of each paper (a ZIP file) in the SBC Dataverse. The administration enables the feature for the event (the chair can request it when requesting the event). Then:

1. In _Event > Information_, section **Dataverse**, click **Connect to the Dataverse** and choose the collection of the event (or use the parent event's collection). By default the SBC Dataverse is used; an event can also use another Dataverse server, registered with the API token of your account (stored encrypted).
2. In _Submissions > Tracks_, a track can choose a **Dataverse subcollection**, and each track file can be marked **Integrate**. Once the track is saved, a track file that accepts only the format "Other" (the ZIP of the artifact) can have **validation rules**: required files in the ZIP, no executables, an author declaration or required metadata (description, keywords, links).
3. Choose when the artifact is sent with **Send to the Dataverse when the article is accepted**: when off, the artifact goes to the Dataverse as a draft right after the upload and waits for your validation; when on, it is only sent after the paper is accepted and you **notify the authors**, and it goes straight to the SBC review. The choice is locked once datasets exist.
4. In _Submissions > Dataverse deliveries_ (shown only for events connected to a collection), follow every delivery, filter by status and **Approve** (the draft goes to the SBC review) or **Request adjustments** (your comment is shown to the author). The SBC librarian publishes the dataset and issues the DOI.

The Submissions list and _Publication > Publication status_ can show the Dataverse status, the dataset DOI and the artifact badges (Available, Functional, Sustainable, Reproducible).

### Bulk uploads

The superuser can enable, per event, three bulk uploads in _Event > Information > Extra features_: **Users/authors upload** and **Submissions upload** (in _Submissions_) and **Review assignment upload** (in _Reviews_). The chairs then see the corresponding items in the menu.

### Accessibility

Every user can open the **Accessibility** panel (a button available on every page) to adjust the interface: profiles (Low vision, Dyslexia, ADHD and concentration, Motion sensitive), text size, font, spacing, high contrast, color filters, highlighted links, stronger focus, large cursor, paused animations, a reading guide or mask, a focus mode for submission and review pages and the VLibras translator. The panel also lists the keyboard shortcuts and links to "About accessibility in JEMS".

![Accessibility panel](images/manual/accessibility-panel.png#themed "Accessibility panel")
