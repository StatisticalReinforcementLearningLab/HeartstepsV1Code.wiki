This is a space to record questions and answers about the structure of the data, code, or anything else. Feel free to tag contributions with your initials.

--
##EMA Data
* contextID is supposed to identify each user-EMA combination. Why are some EMAs associated with more than one contextID? Is this issue resolved in [workspace.csv.R](../blob/master/workspace.csv.R)?
 > As of a few months ago, we weren't sure why this was happening (see summary.pdf in Box or summary.Rnw). I believe we were able to do some ad-hoc matching to align and group everything, but I'll look into this. -NJS

* If a user does not answer an EMA question, is a row created in [[EMA_Response|Table-EMA_Response]]?

* What is the "one-hour window" after the EMA is sent to the user? Are engagements and responses not recorded if they take place more than one hour after the EMA notification? 

* What constitutes a single "engagement" with the EMA?

* How are rows populated in EMA_Context_Engaged? Is it possible that some engagements with the EMA have no associated rows in this table? 
  >BGL: There are many user-EMA combinations with recorded notifications (in [[notify|notify-Data-Frame]]) or responses (in [[ema|ema-Data-Frame]]) but no row in [[engage|engage-Data-Frame]]. So it is possible that if the user answers all the questions immediately after receiving the notification, then no row is recorded in EMA_Context_Engaged (still investigating).

* How can we interpret interaction_count (in [[EMA_Context_Engaged|Table-EMA_Context_Engaged]]), interaction.count (in [[engage|engage-Data-Frame]]), and interaction.count (in [[daily|daily-Data-Frame]])? There are rows in [[engage|engage-Data-Frame]] for which interaction.count is 0, which implies that an "interaction" is different from an "engagement".
  > BGL: daily$interaction.count is the sum of engage$interaction.count for each user-ema.date combination. 