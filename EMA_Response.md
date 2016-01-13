Attribute | Possible Values | Description | Notes
--- | --- | --- | ---
emaID | String | Key.
userID | String (email address) | Unique identifier for user.
contextID | String | References a row in EMA_Context_Notified, EMA_Context_Completed and EMA_Context_Engaged. | **Unreliable.**
time_stamp | DateTime (yyyy-mm-dd HH:mm:ss) | The date/time when the response was sent to the server.
message | A suggestion message or "N/A" | Text of the suggestion given earlier in the day which is referenced in EMA questions 6 and 7. | For EMA question 6 (7), the user is asked why he/she rated a particular suggestion a thumbs-down (thumbs-up).
message_time | DateTime (yyyy-mm-dd HH:mm:ss) | The time at which the user responded to the suggestion ("message") referenced by EMA questions 6 & 7.
order | Integer | The order of this ema response. | Should be used to determine actual ordered question set in place of `ema_set_today` in [EMA_Context_Notified](EMA_Context_Notified).
question | String | Identifier of the question associated with a particular response (1-8, research1-research4)
response | String | The user's response to this ema question.
other | String or <null> | One of the response choices is "other", where the user has to put in a free response. This is the text of the free response.