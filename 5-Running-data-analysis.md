1. Ensure your system has [M+Box mounted](1-Mounting-box).

2. Start an R session.

3. Run the following R commands, replacing `LOCALPATH` with the path to your local copy of the heartstepsdata git repository.
```R
source("LOCALPATH/init.R")
load(paste0(sys.var$mbox.data, "analysis.RData")
```
If you do not have a local copy, run:
```R
sys.var <- switch(Sys.info()["sysname"],
                  "Windows" = list(locale = "English",
                                   mbox = "Z:/HeartSteps/"),
                  "Darwin" = list(locale = "en_US",
                                  mbox = "/Volumes/dav/HeartSteps/"),
                  "Linux" = list(locale = "en_US.UTF-8",
                                 mbox = "~/mbox/HeartSteps/"))
sys.var$mbox.data <- paste(sys.var$mbox, "Data/", sep = "")
Sys.setlocale("LC_ALL", sys.var$locale)
Sys.setenv(TZ = "GMT")
load(paste0(sys.var$mbox.data, "analysis.RData")
```
