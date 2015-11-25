Attribute | Possible Values | Description
--- | --- | ---
emaID | String | Key.
userID | String (email address) | Unique identifier for user.
contextID | String | References a row in EMA_Context_Notified, EMA_Context_Completed and EMA_Context_Engaged.
time_stamp | DateTime (yyyy-mm-dd HH:mm:ss) | The date/time when the response was sent to the server.
message | A suggestion message or "N/A" | For EMA 6 and 7, the user answers why he/she responded the way he/she did. Message is the suggestion message that the user responded to.
message_time | DateTime (yyyy-mm-dd HH:mm:ss) | The time at which the user responded to the "message".
order | Integer | The order of this ema response.
question | String | The question type of this ema response.
response | String | The user's response to this ema question.
other | String or <null> | One of the response choices is "other", where the user has to put in a free response. This is the text of the free response.
userID | String (email address) | Unique identifier for user.
