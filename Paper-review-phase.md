The paper submission phase has the following configuration steps: 

1. Adjust the e-mail templates that are related to the review phase. Go to _Settings > Email Templates_. There are 11 templates that can be configured. Some of them are shown in the figure.

![](https://github.com/ComputerNetworks-UFRGS/jems3-frontend/blob/development/src/assets/images/wiki/image_10.png)

2. Add or invite TPC members

TPC members can be invited or added directly to the TPC list. To add a member to the TPC go to _People > TPC Members_ and search for members that are already registered in JEMS. Optionally, a new user can be created and added to the TPC.

![](https://github.com/ComputerNetworks-UFRGS/jems3-frontend/blob/development/src/assets/images/wiki/image_11.png)

Alternatively, TPC members can be added to an invitation list. To do so, search for existing users using the corresponding search bar (or create a new user). An invitation list can also be inherited from another event.

After defining the invitation list, select the members that will receive the invitation e-mail and click on "Send" as shown in the figure.

![](https://github.com/ComputerNetworks-UFRGS/jems3-frontend/blob/development/src/assets/images/wiki/image_12.png)

3. Configure the review form

The review form can be accessed in _Settings > Review form_. To edit the review form click on "Edit".

![](https://github.com/ComputerNetworks-UFRGS/jems3-frontend/blob/development/src/assets/images/wiki/image_13.png)
 
Questions can be added, modified, or removed from the review form. Alternatively, you can import questions from other events. Questions can be defined using three different formats: checkbox, radio buttons, or text. For checkbox and radio buttons you must define two parameters: a Global Weight and a Weight. The sum of all (global) weights should be either 1 (one) or 0 (zero). These weights are used to calculate the average and the global (weighted) average of the paper, as follows:

* Average (Avg) = sum(average(i))/N, where i: {1..N}, and N is the number of reviews of the paper
* Global average (GAvg) = sum(average(i)*weight(i))/sum(weight(i)), where i: {1..N}, and N is the number of reviews of the paper

The average and weight of the ith review is given by:

* average(i) = sum(score(j)/max_score * weight_question(j) * 10, where j: {1..M}, and M is the number of questions that have a score in review i
* weight(i) = sum(score(j)/max_score * global_weight_question(j), where j: {1..M}, and M is the number of questions that have a score of review i

The variables weight_question(j) and global_weight_question(j) are defined in the review form for each question (checkbox or radio). These are subjected to:

* 0 <= sum(weight_question(j)) <= 1
* 0 <= sum(global_weight_question(j)) <= 1

Example: 

Suppose the review form has 3 questions configured as follows:

1 - ORIGINALITY: 1 ~ 5 , Weight 0.5, Global Weight 0.0

2 - RECOMMENDATION: 1 ~ 5 , Weight 0.5, Global Weight 0.0

3 - CONFIDENCE IN THE EVALUATION: 1 ~ 5 , Weight 0.0, Global Weight 1.0

And the reviews are filled as follows:

Questions  | 1 | 2 | 3 | average(i) | weight(i) |
-----------+---+---+---+------------+-----------|
Reviewer 1 | 4 | 4 | 3 |      8     |    0.6    |
Reviewer 2 | 5 | 5 | 5 |     10     |    1.0    |
Reviewer 3 | 5 | 5 | 5 |     10     |    1.0    |
------------------------------------------------

average(1) = (4/5 * 0.5 + 4/5 * 0.5 + 3/5 * 0.0) * 10 = 8

average(2) = (5/5 * 0.5 + 5/5 * 0.5 + 5/5 * 0.0) * 10 = 10

average(3) = (5/5 * 0.5 + 5/5 * 0.5 + 5/5 * 0.0) * 10 = 10

weight(1) = (4/5 * 0.0 + 4/5 * 0.0 + 3/5 * 1.0) = 0.6

weight(2) = (5/5 * 0.0 + 5/5 * 0.0 + 5/5 * 1.0) = 1.0

weight(3) = (5/5 * 0.0 + 5/5 * 0.0 + 5/5 * 1.0) = 1.0

Avg = (8 + 10 + 10) / 3 = 9.33
GAvg = (8 * 0.6 + 10 * 1.0 + 10 * 1.0) / (0.6 + 1.0 + 1.0) = 9.53

4. Configure the review
5. Assign reviews to the TPC members
6. Notify reviewers
7. Monitor reviewers





Next phase: [Rebuttal and Discussion phase](https://github.com/ComputerNetworks-UFRGS/jems3-frontend/wiki/Rebuttal-and-discussion-phase)
