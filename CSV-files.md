Here we list all of the CSV files for data from HeartSteps, Jawbone, Google Fit and the intake/exit interviews. Tables that played a role in constructing the analysis data frames are documented further on individual wiki pages, linked from the table name.

The notes give limitations or complications around use of the *data available* from each file for analysis. Underlying reasons for these issues are documented on the [data issues](Data-issues) wiki page. We emphasize "data available" because essentially every app-based source is subject to missingness; this topic is covered in the [data issues](Data-issues) page and the [data summary](Running-the-data-summary).

Table | Description | Notes
--- | --- | ---
[EMA_Completed](EMA_Completed) | Intended to record EMA completion status and time of any completion. | Used only for time zone information; completion status is inferred from EMA_Response.
[EMA_Context_Engaged](EMA_Context_Engaged) | Captures the context in which the user engaged with the EMA. | What constitutes an engagement is not clear, but generally corresponds to interactions with the EMA questions *after* the initial interaction via the EMA notification.
[EMA_Context_Notified](EMA_Context_Notified) | Captures the context at the time of EMA notification. Also intended to record the planning status and EMA questions provided. | Used only for context; planning and questions provided are inferred from EMA_Response, Structured_Planning_Response and Unstructured_Planning_Response.
[EMA_Response](EMA_Response) | Provides the user's answers to each EMA question.
[Heartsteps_Usage_History](Heartsteps_Usage_History) | Captures HeartSteps usage; user interaction with the 4 main pages of the HeartSteps app interface.
[Momentary_Decision](Momentary_Decision) | Captures the context and result at each decision point for deciding whether or not an activity suggestion is provided.
Motivational_Message | Gives each motivational message the user entered into the home page of the HeartSteps app.
[Response](Response) | Captures the context and interaction result (thumbs up/down, snooze, timed out) of the activity suggestion notification.
[Snooze_FromInApp](Snooze_FromInApp) | Records the times at which the user enabled snooze from the HeartSteps app (as opposed to interaction with an activity suggestion).
[Structured_Planning_Response](Structured_Planning_Response) | Provides the structured planning options selected by the user.
[Unstructured_Planning_Response](Unstructured_Planning_Response) | Provides the text the user entered when prompted to complete unstructured planning.
[User_Addresses](User_Addresses) |  When the user updates his or her home or work address, we capture the updated value and update the values in User_Data. 
[User_Calendars](User_Calendars) | When the user updates his or her calendar accounts, we capture the updated value. 
User_Data | Table of all users. 
[User_Decision_Times](User_Decision_Times) | When the user updates his or her suggestion message decision randomization and ema time slots, we capture the updated value. 
User_Last_Updated | When the phone communicates with the server, we update the last_updated time for the user.
Valid_Jawbone_Email_Addresses | When the phone communicates with the server, we update the last_updated time for the user. 
Valid_User_Email_Addresses | When the phone communicates with the server, we update the last_updated time for the user. 
[Weather_History](Weather_History) | The server looks at all of the gps_coordinates received throughout the day and composes a list of unique cities. For the cities, the server fetches the high, morning and total precipitation for the day.
