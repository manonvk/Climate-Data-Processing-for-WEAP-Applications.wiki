---
title: "Correcting Precipitation and Temperature Data"
output: github_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

## Summary of Script

Purpose: correct temperature and precipitation data from local climate stations. Includes the following processes:

1. Subsets data for a selected period of record 
2. Eliminate (by replacing with NA) precipitation data < 0 and when temp data = "SD" or other nonnumeric values
3. Identifies and replaces with "NA" the "extreme" precip and temp values (requires user-defined threshholds!!!!)
4. Calculate %NA for all stations and eliminates stations above threhhold (requires setting/experimenting threshhold and manually cycling through Precip, Temp_Min and Temp_Max data frames. You must go through all three variables before continuing to step 5). This step is optional and can be turned off in "USER-defined variables".
5. Subsets the Temp data so that Temp_Max and Temp_Min have the same stations
6. Identifies errors in which Temp_Min > Temp_Max (requires looking at output error document and checking/fixing values in read-in file by hand before continuing)

!! IMPORTANT: Step 3 requires the setting of some user-defined threshholds. A summary of max/min/mean values per station can be used for this.
!! IMPORTANT: Step 4 requires some trial-and-error to reach an adequate %NA threshhold... relevant to the decision could be the resulting number of stations, the location of the stations, etc (there exist other scripts to investigate these deciding factors)
!! Important: Step 6 requires manually fixing errors in original temp files (based on output error file) 

!! IMPORTANT: Be sure to look at sample input files to maintain proper format. 

## Including Code

You can include R code in the document as follows:

```{r cars}
summary(cars)
```

## Including Plots

You can also embed plots, for example:

```{r pressure, echo=FALSE}
plot(pressure)
```

Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.
