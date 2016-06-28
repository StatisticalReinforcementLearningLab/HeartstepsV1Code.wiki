1. Ensure your system has [M+Box mounted](1-Mounting-box).

2. Start an R session.

3. Run the following R commands, replacing `LOCALPATH` with the path to your local copy of the heartstepsdata git repository.
```R
source("LOCALPATH/init.R")
load(paste0(sys.var$mbox.data, "analysis.RData")
```
If you do not have a local copy, download the "Raw" file [init.R](../blob/master/init.R) to your working directory and use simply `source("init.R")`.
