Here we detail the data frames contained in the environment loaded by `analysis.RData`.
`analysis.RData` is located in **MBox > HeartSteps > Data** and is constructed by running `workspace.analysis.R`.

BGL :Also listing data frames created by workspace.csv.R

Data Frame | Description
--- | ---
[users](users-Data-Frame) | Information about user demographics, intake/exit times, and responses from intake and exit surveys.
[daily](daily-Data-Frame) | Information about daily EMAs (including the context in which the EMA was provided, the user's responses, content of EMA) and total daily stepcount from both Jawbone and Google Fit.
[suggest](suggest-Data-Frame) | Contains information about suggestions, including the context in which they were provided, the user's response (good/bad), and availability at each treatment occasion. 
[jbslot](jbslot-Data-Frame) | Contains minute-by-minute step counts from the Jawbone API and basic identifying features of each user.
[gfslot](gfslot-Data-Frame) | Contains step counts from Google Fit, by epoch of activity (Google Fit provides step counts aggregated from bouts of activity), as well as basic identifying features of each user.
[ema](ema-Data-Frame)| Row for each user-ema-question (generated from EMA_Response.csv)
[engage](engage-Data-Frame)| Generated from EMA_Context_Engaged.csv, presumably one row per engagement with the EMA (?)
[notify](notify-Data-Frame)| Generated from EMA_Context_Notified.csv
[plan](plan-Data-Frame)| Generated from Structured_Planning_Response and Unstructured_Planning_Response