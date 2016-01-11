FIXME: Clarify what is meant by "EMA was notified".

Attribute | Possible Values | Description | Notes
--- | --- | --- | ---
contextID | String | Key. | **Unreliable.** Doesn't include all values found in other tables, different contextIDs assigned to same EMA.
userID | String (email address) | Unique identifier for user.
ema_set_today | String (each ema tag separated by ",") | The exact order of questions provided in the EMA. | **Unreliable.** Race condition. Order should be inferred from [EMA_Response](EMA_Response), but is not entirely recoverable.
notified_time | DateTime (yyyy-mm-dd HH:mm:ss) | The date/time when the notification for each EMA was pushed to the user.
gps_coordinate | String (latitude_longitude) | User's GPS coordinates (location) at the time the EMA was notified.
front_end_application | String | The Android _package name_ of the app the user was using when the EMA was notified. If the screen was turned off (i.e. the user was not engaging with the phone), then "NA".
calendar | String ("free" or "busy") | The user's calendar busyness. The value is determined by looking at the user's entire specified calendar accounts schedule between the notified_time and 60 minutes later from then. | Unused.
city | String | The city computed from "gps_coordinate". Server computes this value.
recognized_activity | STILL, ON_BICYCLE, WALKING, RUNNING, ON_FOOT, IN_VEHICLE, UNKNOWN | Based on Google Activity Recognition on Android device. The recorded value is the activity with the highest sum of "confidence number" over 90 second operations.
location_category | work, home, or the category of the location | Server computes this value based on gps_coordinate.
location_exact | work, home, or the exact name of the location | Server computes this value based on gps_coordinate.
distance | Double | If the location_category is either work or home, distance (in meters) between where the phone was when the ema was notified and work/home. Otherwise, this is the distance between the gps_coordinate and the closest known location_exact.
home | String (latitude_longitude) | The coordinate of the home address
work | String (latitude_longitude) | The coordinate of the work address
planning_today | no_planning, structured, unstructured | Type of planning delivered with this EMA. | **Unreliable.** Race condition. Inferred from [EMA_Response](EMA_Response) for completed EMAs, but still largely unknown.
snow | Double | The precipitation amount of snow in mm. Server computes this value. 
precipitation_chance | Double (between 0 and 100) | The precipitation chance between when the ema was notified and 1 hour after.
weather_condition | Clear, misting, rain, partly cloudy, overcast etc | Weather wunderground's (API) classification of current weather type at the time the ema was notified.
temperature | Double | In degrees Celsius. Server computes this value based on gps_coordinate.
windspeed | Double | In miles per hour. Server computes this value based on gps_coordinate.
