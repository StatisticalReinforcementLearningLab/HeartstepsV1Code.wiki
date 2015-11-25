## Questions/Notes

* If someone does an EMA, it's possible to not have an entry in this table
* Andy: If they get planning, they'll have a record here. But is this if they get planning and _do_ planning?
* If they've done planning, there is almost always an entry here.
* If they engage, that almost always implies they did the whole thing.
* We need to fill in planning status for people who never responded. If we can safely assume they never saw their planning status, we can just regenerate it. We have no way of checking it.
* For the scenario in which there's some interaction with the EMA and there's no response, can we buy what Andy's saying and not worry about it?
* Time zone issue is a problem for EMA data: people can schedule EMA very late at night and go into the next day.
* If phone is off/not connected to server, participant is unavailable

Attribute | Possible Values | Description
--- | --- | ---
contextID | String | References a row in EMA_Context_Notified
userID | String (email address) | Unique identifier for user.
engaged_time | DateTime (yyyy-mm-dd HH:mm:ss) | The date/time when the user engages with the ema.
gps_coordinate | String (latitude_longitude) | Location at the time when the user engaged with the ema.
recognized_activity | STILL, ON_BICYCLE, WALKING, RUNNING, ON_FOOT, IN_VEHICLE, UNKNOWN | "Based on Google Activity Recognition on Android device. The recorded value is the activity with the highest sum of "confidence number" over 90 second operations."
location_category | work, home, or the category of the location | Server computes this value based on gps_coordinate.
location_exact | work, home, or the exact name of the location | Server computes this value based on gps_coordinate.
calendar | "String ("free" or "busy")" | The user's calendar busyness. The value is determined by looking at the user's entire specified calendar accounts schedule between the notified_time and 60 minutes later from then.
city | String | "The city computed from "gps_coordinate". Server computes this value."
distance | Double | If the location_category is either work or home, distance (in meters) between where the phone was when the ema was notified and work/home. Otherwise, this is the distance between the gps_coordinate and the closest known location_exact.
home | String (latitude_longitude) | The coordinate of the home address
work | String (latitude_longitude) | The coordinate of the work address
interaction_count | Integer | The number of times the screen was turned on since the user was notified and until the user began the ema.
snow | Double | The precipitation amount of snow in mm. Server computes this value.
precipitation_chance | Double (between 0 and 100) | The precipitation chance between when the user engaged with the ema and 1 hour after.
weather_condition | Clear, misting, rain, partly cloudy, overcast etc | Weather wundergroun's (API) classification of current weather type at the time the user engaged with the ema.
temperature | Double | In degress Celsius. Server computes this value based on gps_coordinate.
valid | "true", "false" | "If true, then the recognized_activity is valid. If false, then the recognized_activity value is "N/A". The recognized_activity value must be looked up in EMA_Context_Notified. False value is a result of an incidence where the user engages with the ema within 90 seconds after the ema is notified."
windspeed | Double | In miles per hour. Server computes this value based on gps_coordinate.
