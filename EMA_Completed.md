Attribute | Possible Values | Description
--- | --- | ---
contextID | String | Key
userID | String (email address) | Unique identifier for user
completed | "true" or "false" | **Unreliable.** Indicates whether this particular ema was completed (true) or not completed (false)
time_stamp | DateTime (yyyy-mm-dd HH:mm:ss) | If "completed" is "false", then the time_stamp is the time at which this ema was notified. If "completed" is "true", then the time_stamp is the time at which the user completed this (identified by contextID) ema.
