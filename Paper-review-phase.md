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

<image>
 
Questions can be added, modified, or removed from the review form. Alternatively, you can import questions from other events. Questions can be defined using three different formats: checkbox, radio buttons, or text. For checkbox and radio buttons you must define two parameters: a Global Weight and a Weight. The sum of all (global) weights should be either 1 (one) or 0 (zero). These weights are used to calculate the average and the global (weighted) average of the paper, as follows:

* Average (Avg) = sum(average(i))/N, where i: {1..N}, and N is the number of reviews
* Global average (GAvg) = sum(average(i)*weight(i))/weight(i), where i: {1..N}, and N is the number of reviews

The average and weight of the ith review is given by:

* average(i) = sum(score(j)/max_score * weight_question(j) * 10, where
* weight(i) = sum(score(j)/max_score * global_weight_question(j)

Global weight: the weight of the review
Weight: the weight of each question


4. Configure the review
5. Assign reviews to the TPC members
6. Notify reviewers
7. Monitor reviewers





Next phase: [Rebuttal and Discussion phase](https://github.com/ComputerNetworks-UFRGS/jems3-frontend/wiki/Rebuttal-and-discussion-phase)
