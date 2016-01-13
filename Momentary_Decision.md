Attribute | Possible Values | Description | Notes
--- | --- | --- | ---
decisionID | String | Key. | **Unreliable**. Subject to race condition.
userID | String (email address) | Unique identifier for user.
calendar | String ("free" or "busy") | The user's calendar busyness. The value is determined by looking at the user's entire specified calendar accounts schedule between the message decision randomization and 60 minutes later from then.
time_stamp | DateTime (yyyy-mm-dd HH:mm:ss) | The local time at which the message randomization is sent back to the phone.
day_Of_Week | Mon, Tues, Wed, Thurs, Fri, Sat, Sun | Server computed based on time_stamp.
city | String | The city computed from "gps_coordinate". Server computes this value.
recognized_activity | STILL, ON_BICYCLE, WALKING, RUNNING, ON_FOOT, IN_VEHICLE, UNKNOWN | Based on Google Activity Recognition on Android device. The recorded value is the activity with the highest sum of "confidence number" over 90 second operations.
location_category | work, home, or the category of the location | Server computes this value based on gps_coordinate.
location_exact | work, home, or the exact name of the location | Server computes this value based on gps_coordinate.
distance | Double | If the location_category is either work or home, distance (in meters) between where the phone was when the message decision randomization was sent and work/home. Otherwise, this is the distance between the gps_coordinate and the closest known location_exact.
home | String (latitude_longitude) | The coordinate of the home address
work | String (latitude_longitude) | The coordinate of the work address
front_end_application | String | The Android package name of the application that the user was using when the message decision randomization was sent. If the screen was turned off (i.e. the user was not engaging with the phone), then "NA".
gps_coordinate | String (latitude_longitude) | Location at the time when the message decision randomization was sent to the server.
is_prefetch | "true" or "false" | If true, then this momentary_decision row is a prefetch (not intended to notify the user, but keep as a backup message in case the user does not have internet connection at the time of the actual message decision randomization. If false, then this momentary_decision row is the actual message decision randomization.
is_randomized | "true" or "false" | The 60%-40% randomization computed on the Android device. If true, and is_prefetch is false, then notify the user unless the recognized_activity and snooze_status values indicate otherwise. If false, do not notify the user.
notify | "True" or "False" | If recognized_activity is "WALKING" or "RUNNING" or "IN_VEHICLE", then the is_randomized is overridden to "False". Only if notify is "True" is this momentary_decision is notified to the user.
snow | Double | The precipitation amount of snow in mm. Server computes this value.
precipitation_chance | Double (between 0 and 100) | The precipitation chance between when the message decision randomization is sent and 1 hour after.
weather_condition | Clear, misting, rain, partly cloudy, overcast etc | Weather wundergroun's (API) classification of current weather type at the time the message decision randomization is sent.
temperature | Double | In degress Celsius. Server computes this value based on gps_coordinate.
returned_message | String | The message that the user sees on the Android device. If notify is "False", then the returned_message is "do_not_notify".
snooze_status | "true" or "false" | True if snoozed, false if not snoozed.
time_slot | "morning", "lunch", "afternoon", "evening", "dinner" | The time slot of this message decision randomization.
valid | "true", "false" | If true, then the recognized_activity is valid. If false, then the recognized_activity value is "N/A".
windspeed | Double | In miles per hour. Server computes this value based on gps_coordinate.
