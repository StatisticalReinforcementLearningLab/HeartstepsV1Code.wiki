Attribute | Possible Values | Description
--- | --- | ---
userID | String (email address) | Unique identifier for user.
decisionID | String | The same decisionID exists in Momentary_Decision. This row is the response to a row in Momentary_Decision with the same decisionID.
calendar | String ("free" or "busy") | The user's calendar busyness. The value is determined by looking at the user's entire specified calendar accounts schedule between when the user responds to the suggestion message and 60 minutes later from then.
city | String | The city computed from "gps_coordinate". Server computes this value.
distance | Double | If the location_category is either work or home, distance (in meters) between where the phone was when the user responded to the suggestion message and work/home. Otherwise, this is the distance between the gps_coordinate and the closest known location_exact.
gps_coordinate | String (latitude_longitude) | Location at the time when the user responded to the suggestion message.
home | String (latitude_longitude) | The coordinate of the home address
work | String (latitude_longitude) | The coordinate of the work address
interaction_count | Integer | The number of times the phone screen turned on (i.e. the number of times the user interacted with the phone) before responding to the suggestion message.
recognized_activity | STILL, ON_BICYCLE, WALKING, RUNNING, ON_FOOT, IN_VEHICLE, UNKNOWN | Based on Google Activity Recognition on Android device. The recorded value is the activity with the highest sum of "confidence number" over 90 second operations.
location_category | work, home, or the category of the location | Server computes this value based on gps_coordinate.
location_exact | work, home, or the exact name of the location | Server computes this value based on gps_coordinate.
notified_time | DateTime (yyyy-mm-dd HH:mm:ss) | The time at which the suggestion message was notified to the user.
notification_message | String | The suggestion message to which the user responded.
snow | Double | The precipitation amount of snow in mm. Server computes this value.
precipitation_chance | Double (between 0 and 100) | The precipitation chance between when the user responded to the suggestion message and 1 hour after.
weather_condition | Clear, misting, rain, partly cloudy, overcast etc | Weather wundergroun's (API) classification of current weather type at the time the user responded to the suggestion message.
temperature | Double | In degrees Celsius. Server computes this value based on gps_coordinate.
responded_time | DateTime (yyyy-mm-dd HH:mm:ss) | The time at which the user responded to the suggestion message.
response | no_response, good, bad, snoozed_for_<X>_hours | The response from the user to the suggestion message. If "no_response", then the user never responded to the suggestion message.
time_lag | Integer | The time lag, in seconds, between when the message was notified to the user and when the user responded to it.
windspeed | Double | In miles per hour. Server computes this value based on gps_coordinate.
timezone |  | Time zone for responded time
