Attribute | Possible Values | Description
--- | --- | ---
userID | String (email address) | Unique identifier for user.
duration | Integer | Duration, in seconds, between time_started and time_finished.
list_of_options | String (each option separated by "@") | The entire list of options the user was presented with.
response | String | One of the options from "list_of_options" that the user chose for this structured planning response.
time_started | DateTime (yyyy-mm-dd HH:mm:ss) | The time at which the user was presented with the list of options.
time_finished | DateTime (yyyy-mm-dd HH:mm:ss) | The time at which the user selected an option from the list of options.
