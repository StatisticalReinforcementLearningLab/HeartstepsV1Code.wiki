Here we detail the `data.frame`s contained in the environment loaded by `analysis.RData`.
`analysis.RData` is located in **MBox > HeartSteps > Data** and is constructed by running `workspace.analysis.R`.

### Summary of Contents
* [users](users-Data-Frame): Contains information about user demographics, intake/exit times, and responses from intake and exit surveys.
* [daily](daily-Data-Frame): Contains information about daily EMAs (including the context in which the EMA was provided, the user's responses, content of EMA) and total daily stepcount from both Jawbone and Google Fit.
* [suggest](suggest-Data-Frame): Contains information about suggestions, including the context in which they were provided, the user's response (good/bad), and availability at each treatment occasion. 
* [jbslot](jbslot-Data-Frame): Contains minute-by-minute step counts from the Jawbone API and basic identifying features of each user.
* [gfslot](gfslot-Data-Frame): Contains step counts from Google Fit, by epoch of activity (Google Fit provides step counts aggregated from bouts of activity), as well as basic identifying features of each user.