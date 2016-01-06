Attribute | Possible Values | Description
--- | --- | ---
contextID | String | **Unreliable** (Doesn't include all values found in other tables, different contextIDs assigned to same EMA). Key.
userID | String (email address) | Unique identifier for user.
ema_set_today | String (each ema tag separated by ",") | **Unreliable** (Race condition. Order should be inferred from [EMA_Response](EMA_Response), but is not entirely recoverable). The exact order of questions provided in the EMA.
notified_time | DateTime (yyyy-mm-dd HH:mm:ss) | The date/time when this ema was notified to the user.
gps_coordinate | String (latitude_longitude) | Location at the time when the ema was notified to the user.
front_end_application | String | The Android package name of the application that the user was using when the ema was notified. If the screen was turned off (i.e. the user was not engaging with the phone), then "NA".
calendar | String ("free" or "busy") | The user's calendar busyness. The value is determined by looking at the user's entire specified calendar accounts schedule between the notified_time and 60 minutes later from then.
city | String | The city computed from "gps_coordinate". Server computes this value.
recognized_activity | STILL, ON_BICYCLE, WALKING, RUNNING, ON_FOOT, IN_VEHICLE, UNKNOWN | Based on Google Activity Recognition on Android device. The recorded value is the activity with the highest sum of "confidence number" over 90 second operations.
location_category | work, home, or the category of the location | Server computes this value based on gps_coordinate.
location_exact | work, home, or the exact name of the location | Server computes this value based on gps_coordinate.
distance | Double | If the location_category is either work or home, distance (in meters) between where the phone was when the ema was notified and work/home. Otherwise, this is the distance between the gps_coordinate and the closest known location_exact.
home | String (latitude_longitude) | The coordinate of the home address
work | String (latitude_longitude) | The coordinate of the work address
planning_today | no_planning, structured, unstructured | The planning randomization of the ema
snow | Double | The precipitation amount of snow in mm. Server computes this value.
precipitation_chance | Double (between 0 and 100) | The precipitation chance between when the ema was notified and 1 hour after.
weather_condition | Clear, misting, rain, partly cloudy, overcast etc | Weather wunderground's (API) classification of current weather type at the time the ema was notified.
temperature | Double | In degrees Celsius. Server computes this value based on gps_coordinate.
windspeed | Double | In miles per hour. Server computes this value based on gps_coordinate.
