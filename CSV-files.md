Here we list all of the CSV files, for data from HeartSteps, Jawbone, Google Fit and the intake/exit interviews. Tables that played a role in constructing the analysis data frames are documented further on individual wiki pages.

FIXME: These are only the HeartSteps datastore tables.

Table | Description | Source
--- | --- | ---
BucketBookKeeping | Table of all buckets with unique combination of tags. | HeartSteps
[EMA_Completed](EMA_Completed) | When an ema is notified, a unique row is created with a time_stamp and "false" value in thecompleted column. When the user completes the ema, the completed "value" is updated to "true", and the time_stamp is updated for the same unique row. | HeartSteps
[EMA_Context_Notified](EMA_Context_Notified) | When an ema is notified, a unique row is created with a notified_time, as well as many other data, and "false" value in the completed column. When the user completes the ema, the completed "value" is updated to "true", and the time_stamp is updated for the same unique row. | HeartSteps
[EMA_Context_Engaged](EMA_Context_Engaged) | Whenever the user engages with the ema in the 1 hour window after the ema is notified at the user specified time, a unique row is created with an engaged_time, as well as many other data. Each row is related to another row in EMA_Context_Notified by contextID. There can be more than 1 row for the same contextID in EMA_Context_Engaged as the user is free to engage with the ema as many times as he/she would like. FIXME: What defines an engagement? Interaction with the EMA some specific time after notification? Interaction with the EMA after planning? Interaction with planning? Here "interaction" is viewing or additionally providing input? | HeartSteps
[EMA_Response](EMA_Response) | Whenever the user engages with the ema in the 1-hour window after the ema is notified at the user specified time, a unique row is created with an engaged_time, as well as many other data. Each row is related to another row in EMA_Context_Notified by contextID. There can be more than 1 row for the same contextID in EMA_Context_Engaged as the user is free to engage with the ema as many times as he/she would like. | HeartSteps
[Heartsteps_Usage_History](Heartsteps_Usage_History) | Whenever the user engages with the Heartsteps application, we send the usage history to the server. There are 4 main pages in Heartsteps where we capture the usage history. | HeartSteps
MessageList | Table of all messages in the database. | HeartSteps
[Momentary_Decision](Momentary_Decision) | Table of all message decision randomization in the database. | HeartSteps device
Motivational_Message | Table of all user-generated motivational messages in the database. | HeartSteps
[Response](Response) | Table of all user responses to suggestion messages in the database. | HeartSteps
[Snooze_FromInApp](Snooze_FromInApp) | Table of all snoozes triggered from inside the app – not from responses to suggestion messages. | HeartSteps
[Structured_Planning_Response](Structured_Planning_Response) | Table of all structured planning responses from the ema. | HeartSteps
[Unstructured_Planning_Response](Unstructured_Planning_Response) | Table of all unstructured planning responses from the ema. | HeartSteps
[User_Addresses](User_Addresses) | When the user updates his or her home or work address, we capture the updated value and update the values in User_Data. | HeartSteps
[User_Calendars](User_Calendars) | When the user updates his or her calendar accounts, we capture the updated value. | HeartSteps
User_Data | Table of all users. | HeartSteps
[User_Decision_Times](User_Decision_Times) | When the user updates his or her suggestion message decision randomization and ema time slots, we capture the updated value. | HeartSteps
User_Last_Updated | When the phone communicates with the server, we update the last_updated time for the user. FIXME: Times here are pretty much all missing? | HeartSteps
Valid_Jawbone_Email_Addresses | When the phone communicates with the server, we update the last_updated time for the user. | HeartSteps
Valid_User_Email_Addresses | When the phone communicates with the server, we update the last_updated time for the user. | HeartSteps
[Weather_History](Weather_History) | The server looks at all of the gps_coordinates received throughout the day and composes a list of unique cities. For the cities, the server fetches the high, morning and total precipitation for the day. | HeartSteps
