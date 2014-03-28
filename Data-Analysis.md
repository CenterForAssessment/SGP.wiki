Data analysis is conducted using the [R Software Environment](http://www.r-project.org/) in conjunction with the [SGP Package](http://centerforassessment.github.io/SGP/). Broadly, the analysis takes place in 6 steps.

1. [```prepareSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/prepareSGP.R)
2. [```analyzeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/analyzeSGP.R)
3. [```combineSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/combineSGP.R)
4. [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R)
5. [```visualizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/visualizeSGP.R)
6. [```outputSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/outputSGP.R)

Because these steps are almost always conducted simultaneously, the [SGP Package](http://centerforassessment.github.io/SGP/) has wrapper functions 
[```abcSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/abcSGP.R) and [```updateSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/updateSGP.R) 
that "wrap" the above 6 steps into a single function call and simplify the source code associated with the analysis.



```coffee
#####################################################################################
###
### R Script for Demonstration SGP analyses
###
#####################################################################################

### Load SGP Package

require(SGP)
require(SGPdata)


### prepareSGP

Demonstration_SGP <- prepareSGP(sgpData_LONG, data_supplementary=list(INSTRUCTOR_NUMBER=sgpData_INSTRUCTOR_NUMBER))


### abcSGP

Demonstration_SGP <- abcSGP(
	sgp_object=Demonstration_SGP,
	parallel.config=list(BACKEND="PARALLEL", WORKERS=list(PERCENTILES=4, BASELINE_PERCENTILES=4, PROJECTIONS=4, LAGGED_PROJECTIONS=4, SGP_SCALE_SCORE_TARGETS=4, SUMMARY=4, GA_PLOTS=4, SG_PLOTS=1)))


### Save results

save(Demonstration_SGP, file="Data/Demonstration_SGP.Rdata")
```

Running this analysis will internally run the six steps mentioned earlier by performing the following:

1. [```prepareSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/prepareSGP.R) Take exemplar LONG data, and INSTRUCTOR-STUDENT lookup files *sgpData* and *sgpData_INSTRUCTOR_NUMBER*, respectively, and creates the SGP object *Demonstration_SGP* and checks and embeds those data sets into the object.
2. [```analyzeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/analyzeSGP.R) Performs SGP analyses for all years and content areas including student growth percentiles, baseline student growth percentiles, student growth projections, baseline student growth projections, lagged student growth projections, lagged baseline student growth projections. 
3. [```combineSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/combineSGP.R) Merges results from derived from *analyzeSGP* back into the master longitudinal record, *Demonstration_SGP@Data*, and calculates/creates scale scores associated with SGP targets.
4. [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R) Calculates summary tables and puts them results into the *Demonstration_SGP@Data* slot.
5. [```visualizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/visualizeSGP.R) Creates state level summary bubble plots, growth achievement plots (wave charts), and demonstration student growth plots.
6. [```outputSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/outputSGP.R) Exports data in multiple formats: 
  * *Demonstration_SGP_Data_LONG.txt.zip* a pipe delimited copy of *Demonstration_SGP@Data*, the complete master longitudinal record.
  * *Demonstration_SGP_Data_LONG_2013.txt.zip* a pipe delimited copy of the 2013 longitudinal record subsetted from *Demonstration_SGP@Data*.
  * *Demonstration_SGPData_WIDE.txt.zip* a pipe delimited WIDE version of the master longitudinal record, *Demonstration_SGP@Data*.
  * *Demonstration_SGP_INSTRUCTOR_Data.txt.zip* a pipe delimited LONG version of the INSTRUCTOR_NUMBER file merged with the master longitudinal data record.
