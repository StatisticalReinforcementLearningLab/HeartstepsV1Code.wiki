The `users` data frame contains one entry for each participant and 121 variables. The variables in the data frame are logically grouped. The tables below present these variables in the order in which they appear in the data frame, but split into categories.

_This page is not yet complete._

## Variable Categories
* [Intake and Exit Times](#intake-and-exit-times)
* [Demographic Information](#demographic-information)
* [Intake Survey Responses](#intake-survey-responses)
* [Exit Survey Responses](#exit-survey-responses)

---

### Intake and Exit Times
Times of intake and exit are inferred from time of first selection of notification times and time of last notification, respectively. This is currently a stopgap until scheduled interview times are added to the data.

Attribute | Possible Values | Description | [Source](CSV-files) | R Data Type
--- | --- | --- | --- | ---
user |Integer 1-44 | Unique participant identifier |
intake.date | yyyy-mm-dd | Date participant began study, as determined by the first time he/she chose decision times. | [User_Decision_Times](User_Decision_Times) | Date
intake.utime | yyyy-mm-dd hh:mm:ss GMT | Date and time of first selection of notification times, in UTC | User_Decision_Times | POSIXct
intake.tz | Etc/GMT-* | Timezone in which intake was conducted, represented as difference in hours from GMT | User_Decision_Times | character
intake.gmtoff | Integer | Offset to convert from GMT to local timezone, in seconds | User_Decision_Times | numeric
intake.hour | Integer 0-23 | Hour of first selection of notification times (in 24hr time) | User_Decision_Times | numeric
intake.min | Integer 0-59 | Minute of first selection of notification times | User_Decision_Times | numeric
intake.slot | Integer 0-6 | Index of most recently elapsed decision timeslot: 0 = between midnight and morning, 1 = between morning and lunch, ..., 6 = between ema and midnight | workspace.csv.R | integer
last.date | yyyy-mm-dd | Date of last notification delivered | Momentary_Decision | Date
last.utime | yyyy-mm-dd hh:mm:ss GMT | Date and time of last notification sent, in UTC | Momentary_Decision | POSIXct
last.tz | Etc/GMT-* | Timezone in which last notification was delivered, represented as difference in hours from GMT | Momentary_Decision | character
last.gmtoff | Integer | Offset to convert from GMT to local timezone, in seconds | Momentary_Decision

### Demographic Information
Attribute | Possible Values | Description
--- | --- | ---
age||age in years
gender|0=male, 1=female, 2=transgender|
marital|1=single, 2=married, 3=divorced/widowed/separated, 4=domestic partnership, 5=other|marital status
marother|String|participant may provide a marital status not listed in previous question
ethnicity|1=american indian, 2=asian/pacific islander, 3=black/african american, 4=hispanic/latino, 5=white/caucasian, 6=other|ethnicity
ethother|String|participant may provide an ethnicity not listed in previous question
household.size||number of people living in respondent's household
children||number of children of participant
childhome||number of children living in participant's home
occupation|String|occupation
edu||highest level of education completed
vacation|0=no, 1=yes, 2=not sure|does the participant anticipate taking a vacation or going out of town for more than two days at a time during the next six weeks?

### Intake Survey Responses
Attribute | Possible Values | Description
--- | --- | ---
screentime|1=30x/day, 2=10-30x/day, 3=5-9x/day, 4=3-4x/day, 5=1-2x/day, 6= < 1x/day | how often does the participant turn on the screen of his or her mobile phone on a typical day for any reason (check time, send a message, consult calendar, etc)?
sms|1=yes, 2=no|on a typical day, does participant use mobile phone for text messaging/SMS?
messaging|1=yes, 2=no|on a typical day, does participant use mobile phone for other messaging applications?
call|1=yes, 2=no|on a typical day, does participant use mobile phone for voice calls?
email|1=yes, 2=no|on a typical day, does participant use mobile phone for email?
calendar|1=yes, 2=no|on a typical day, does participant use mobile phone for calendar?
web|1=yes, 2=no|on a typical day, does participant use mobile phone for browsing the web?
social|1=yes, 2=no|on a typical day, does participant use mobile phone for social media applications?
other.mobile|String|for what other things does the participant use his or her mobile phone?
fitapp|1=yes, 2=no|does the participant currently use a health or fitness application?
fitapp.names|String|if yes to the above question, which fitness application(s) has the participant used?
tracker|1=yes, 2=no|has the participant ever used a physical-activity tracker such as Nike FuelBand, FitBit, Jawbone UP, etc.?
tracker.names|String|if yes to the above question, which tracker has the participant used?
phonecomfort|from 1 (not at all comfortable) to 5 (very comfortable)|numerical rating of how comfortable the participant feels with his or her mobile phone
compcomfort|from 1 (not at all comfortable) to 5 (very comfortable)|numerical rating of how comfortable the participant feels with computers
shopsoffice|from 1 (strongly agree) to 5 (strongly disagree)|"rathing of statement ""there are shops and restaurants within walking distance (10-15min) of my office"""
pleasantoffice|from 1 (strongly agree) to 5 (strongly disagree)|"rathing of statement ""the area near my office is pleasant to walk around"""
sidewalkoffice|from 1 (strongly agree) to 5 (strongly disagree)|"rathing of statement ""there are sidewalks on most streets around my office"""
detail|from 1 (very inaccurate) to 5 (very accurate)|"rating of the statement ""I pay attention to details"""
prepared|from 1 (very inaccurate) to 5 (very accurate)|"rating of the statement ""I am always prepared"""
carryplans|from 1 (very inaccurate) to 5 (very accurate)|"rating of the statement ""I carry out plans"""
startwork|from 1 (very inaccurate) to 5 (very accurate)|"rating of the statement ""I find it difficult to get down to work"""
wastetime|from 1 (very inaccurate) to 5 (very accurate)|"rating of the statement ""I waste my time"""
duties|from 1 (very inaccurate) to 5 (very accurate)|"rating of the statement ""I shirk my duties"""
makeplans|from 1 (very inaccurate) to 5 (very accurate)|"rating of the statement ""I make plans and stick to them"""
stairs|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""use the stairs instead of the escalator or elevator"" (pre-study)"
walk|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""walk instead of using transportation"" (pre-study)"
parkfar|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""park away from my destination"" (pre-study)"
workoutbreaks|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""use work breaks to be physically active"" (pre-study)"
stand|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""stand up instead of sitting"" (pre-study)"
selfeff.tired|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""I am tired"" (pre-study)"
selfeff.badmood|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""I am in a bad mood"" (pre-study)"
selfeff.notime|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""I feel I don't have the time"" (pre-study)"
selfeff.vaca|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""I am on vacation"" (pre-study)"
selfeff.precip|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""It is raining or snowing"" (pre-study)"
vigact.days|from 0 to 7 (0=no vigorous activity)|number of days of vigorous physical activity in the last seven (pre-study)
vigact.hrs|(X=don't know/not sure)|how much time did you usually spend doing vigorous physical activities on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the hours (pre-study)
vigact.min|(X=don't know/not sure)|how much time did you usually spend doing vigorous physical activities on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the minutes (pre-study)
modact.days|from 0 to 7 (0=no moderate activity)|number of days of moderate physical activity in the last seven (pre-study)
modact.hrs|(X=don't know/not sure)|how much time did you usually spend doing moderate physical activities on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the hours (pre-study)
modact.min|(X=don't know/not sure)|how much time did you usually spend doing moderate physical activities on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the minutes (pre-study)
walk10.days|from 0 to 7 (0=no walking)|number of days of walking for 10 or more minutes in the last seven days (pre-study)
walk.hrs||how much time did you usually spend walking on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the hours (pre-study)
walk.min||how much time did you usually spend walking on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the minutes (pre-study)
sit.hrs||in the past seven days, how much time did you spend sitting on a weekday? Participants wrote their answers in __hours, __minutes form, and this variable represents the hours (pre-study)
sit.min||in the past seven days, how much time did you spend sitting on a weekday? Participants wrote their answers in __hours, __minutes form, and this variable represents the minutes (pre-study)
house|1=detached single-family, 2=townhouses/apartments/condos, 3=mix of single family residences and townhouses/apartments/condos, 4=apartments/condos of 4-12 stories, 5=apartments/condos of >12 stories, 77=don't know/not sure|main type of housing in participant's neighborhood
shopshome|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""many shops, stores, markets, and other places to buy things are within easy walking distance of my home"""
transithome|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""it is within a 10-15 minute walk to a transit stp (such as a bus, train, trolley, or tram) from my home"""
sidewalkhome|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure; 88=does not apply to my neighborhood|"rating of participant's agreement with the statement ""there are sidewalks on most of the streets in my neighborhood"""
canbike|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure; 88=does not apply to my neighborhood|"rating of participant's agreement with the statement ""there are facilities to bicycle in or near my neighborhood, such as special lanes, separate paths and trails, and shared use paths for cyclists and pedestrians"""
recfacilities|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""my neighborhood has several free or low cost recreation facilities, such as parks, walking trials, bike paths, recreation centers, playgrounds, public swimming pools, etc."""
unsafenight|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""the crime rate in my neighborhood makes it unsafe to go on walks at night"""

### Exit Survey Responses
Attribute | Possible Values | Description
--- | --- | ---
exitdate|mm/dd/yyyy|date of exit interview
exittime||
stairs|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""use the stairs instead of the elevator"" (post-study)"
walk|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""walk instead of use transportation"" (post-study)"
parkfar|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""park further away from my destination"" (post-study)"
workoutbreaks|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""use work breaks for physical activity"" (post-study)"
stand|from 1 (never) to 5 (always)|"rating of how likely the participant thinks he or she is to ""stand instead of sit"" (post-study)"
selfeff.tired|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""I am tired"" (post-study)"
selfeff.badmood|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""I'm in a bad mood"" (post-study)"
selfeff.notime|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""I feel I don't have time"" (post-study)"
selfeff.vaca|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""I'm on vacation"" (post-study)"
selfeff.precip|from 1 (not at all confident) to 5 (extremely confident)|"I'm confident I can still be active when... ""It's raining or snowing"" (post-study)"
vigact.days|from 0 to 7 (0=no vigorous activity)|number of days of vigorous physical activity in the last seven (post-study)
vigact.hrs|(X=don't know/not sure)|how much time did you usually spend doing vigorous physical activities on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the hours (post-study)
vigact.min|(X=don't know/not sure)|how much time did you usually spend doing vigorous physical activities on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the minutes (post-study)
modact.days|from 0 to 7 (0=no moderate activity)|number of days of moderate physical activity in the last seven (post-study)
modact.hrs|(X=don't know/not sure)|how much time did you usually spend doing moderate physical activities on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the hours (post-study)
modact.min|(X=don't know/not sure)|how much time did you usually spend doing moderate physical activities on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the minutes (post-study)
walk10.days|from 0 to 7 (0=no walking)|number of days of walking for 10 or more minutes in the last seven days (post-study)
walk.hrs||how much time did you usually spend walking on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the hours (post-study)
walk.min||how much time did you usually spend walking on one of those days? Participants wrote their answers in __hours, __minutes form, and this variable represents the minutes (post-study)
sit.hrs||in the past seven days, how much time did you spend sitting on a weekday? Participants wrote their answers in __hours, __minutes form, and this variable represents the hours (post-study)
sit.min||in the past seven days, how much time did you spend sitting on a weekday? Participants wrote their answers in __hours, __minutes form, and this variable represents the minutes (post-study)
trafficwalk|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure; 88=there are no streets or roads in my neighborhood|"rating of participant's agreement with the statement there is so much traffic on the streets that it makes it difficult or unpleasant to walk in my neighborhood"""
seeactive|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""I see many people being physically active in my neighborhood, doing things like walking, jogging, cycling, or playing sports and active games"""
interest|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""there are interesting things to look at while walking in my neighborhood"""
motor||number of motor vehicles (in working order - cars, trucks, motorcycles) at the participant's household
intersections|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure; 88=there are no streets&roads in my neighborhood|"rating of participant's agreement with the statement ""there are many four-way intersections in my neighborhood"""
sidewalkgood|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""sidewalks in my neighborhood are well maintained (paved, with few cracks) and not obstructed"""
bikegood|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""places for biking (such as bike paths) in and around my neighborhood are well maintained and not obstructed"""
trafficbike|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""there is so much traffic in the streets that it makes it difficult or unpleasant to ride a bicycle in my neighborhood"""
unsafeday|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""the crime rate in my neighborhood makes it unsafe to go on walks during the day"""
placeshome|1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree; 77=don't know/not sure|"rating of participant's agreement with the statement ""there are many places to go within easy walking distance of my home"""