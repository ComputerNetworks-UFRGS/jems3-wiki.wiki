After the reviewers finish their reviews, the event can have two optional activities before the decision: the **rebuttal** and the **discussion**. They are independent: you can use both, only one, or none.

Activity | Who takes part | What it is
-------- | -------------- | ----------
Rebuttal | Authors | A text in which the authors react to the reviews, defending their paper. It needs the authors to be allowed to see the reviews.
Discussion | Reviewers (and chairs, who follow it) | Messages exchanged by the reviewers of a paper, to reach a consensus. Authors never see them.

A typical flow is: the reviewers finish their reviews, the authors read them and write a rebuttal, then the reviewers read the rebuttal, discuss through messages and, if they agree on a new opinion, update their reviews. The discussion can also be used alone, so that reviewers talk among themselves without a rebuttal.

## Enabling the rebuttal and the discussion

Open _Reviews > Configuration_ (page "Review configuration"). The **Checklist** has the same tasks in its **Discussion phase**: _Define rebuttal dates_, _Define discussion period dates_, _Allow TPC to view reviews_ and _Notify reviewers_.

1. In **Rebuttal**, turn on **Enable and show rebuttal** and set when the rebuttal period starts and ends.
2. In **Discussion messages**, turn on **Enable discussion messages** and set when the discussion period starts and ends.
3. In **Reviews visible to authors**, turn on **Authors can view reviews** (and, if you want, **Authors can view review scores**). Without it the authors have nothing to reply to.
4. In **Reviews visible to reviewers**, choose **All**, so that each reviewer can read the reviews of the others before discussing.
5. Click **Save changes**.

![Rebuttal and discussion periods in the review configuration](images/manual/review-settings.png#themed "Review settings: the Rebuttal and Discussion messages sections")

In a multi-round event, rebuttal and discussion are set per round; the messages and rebuttals of previous rounds are shown as read-only. See [Multi-Round Review](Multi-Round-Review).

## What each person sees

* **Authors** write the rebuttal on the page of their submission, while the rebuttal period is open. When they send it, the first author receives an e-mail (template _On rebuttal send_). They never see the discussion messages.
* **Reviewers** and **chairs** see the rebuttal and exchange discussion messages on the submission page, while the discussion period is open. Each new message is sent by e-mail to the reviewers of the paper and to the chairs (template _On discussion message send_). Chairs can delete a message.
* **Who wrote each message.** The messages are written by reviewers. By default, a TPC member sees the messages of the other reviewers without a name: they appear as _Reviewer #1_, _#2_ and so on. If you set **Show reviewers' identity to > All** in the review configuration, TPC members see who wrote each message. The chairs always see the senders (except when the reviewer's identity is hidden from the chairs because of a chair-authored paper, see [Paper Review](Paper-Review)). Each person always sees their own messages as theirs. With only 2 reviewers, each one obviously knows who wrote the other message.
* **Reviewers can change their reviews** during this time if the discussion leads to a consensus (unless the review is blocked after the deadline).

## Opening the discussion

When the discussion period starts, reviewers are **not notified automatically**: the chair must tell them that they can discuss the reviews. There are two ways:

1. Send an e-mail to all reviewers in _Emails > Send email_. Choose **Reviewers** as recipients (you can restrict them to a track, a submission group or a TPC group), and say that they can discuss the reviews if they find it necessary.
2. Send an initial discussion message in the papers whose reviews conflict. To find them, use the span: in _Submissions > Submissions list_, show the column **Span of scores** (menu of columns, group _Reviews and scores_), sort by it, and compare it with the limits of _Review conflict detection_ in the review configuration.

Next phase: **[Selection Phase](Selection-Phase)**
