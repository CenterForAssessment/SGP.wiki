This wiki page provides **SGP** data formatting/preparation documentation for
utilizing the higher level utility functions of the [SGP package](http://sgp.io) 
(Betebenner, VanIwaarden, Domingue, and Shang, 2014). To help illustrate these formatting 
specifications there is an exemplar data set, **sgpData_LONG**, embedded within
the [SGP Package](https://github.com/CenterForAssessment/SGP).  Ensuring your data is set up in the proper format will minimize 
later problems often encountered in running SGP analyses. 


Data must be in long format
---------------------------

The first and most basic requirement for the data is that it
be in long, as opposed to wide, format. For our purposes, this means
that each row represents a unique *student* by *content area* by *year*
combination. Thus, in the final long file, each student, by content area by year
identifier must be unique. 

By contrast, in wide formatted data a row represents a unique student and contains 
all available information for that student. For example, here are the first four rows 
(and only the first 7 columns) of the sample data:

```
> sgpData_LONG[1:4,1:7]
       ID LAST_NAME FIRST_NAME CONTENT_AREA      YEAR GRADE SCALE_SCORE
1 1000372   Daniels      Corey  MATHEMATICS 2011_2012     3         435
2 1000372   Daniels      Corey  MATHEMATICS 2012_2013     4         461
3 1000372   Daniels      Corey  MATHEMATICS 2013_2014     5         444
4 1000372   Daniels      Corey      READING 2011_2012     3         523
```

Notice that the same student is in each row, but that the rows represent
different year and content area combinations. This is what is meant by *long* formatted data.

Required Variables
------------------

The following table gives the variables that are required for the
calculation of Student Growth Percentiles and how they should be
formatted (if applicable).

-   `ID` This column contains the unique student identifiers. This variable is of class character.
-   `CONTENT_AREA` This column describes the content area for a given row. Most data sets would 
     presumably contain *MATHEMATICS* and *READING*, but other values are possible. These values 
     must be capitalized. If analyses utilize embedded meta-data contained in [SGPstateData](https://github.com/CenterForAssessment/SGPstateData), then 
     these names must match the states’ assessment information contained in the [SGPstateData](https://github.com/CenterForAssessment/SGPstateData) 
     object that is embedded within the [SGP Package](https://github.com/CenterForAssessment/SGP).  
     Please contact @dbetebenner to have meta-data added to this object.

-   `YEAR` This column gives either the academic year (e.g., *2011_2012*
    as in the sample data) or the year in which the assessment took
    place (e.g., *2011*). This variable is of class *character*.

-   `GRADE` The grade in which the assessment was administered. The
    column of this class should be set to *character*.

-   `SCALE_SCORE` The assessment scale score for each observation. This
    column’s class should be set to *integer* or *numeric*.

-   `VALID_CASE` This column identifies those students who should be
    included in subsequent analyses (value set to *VALID_CASE*) and
    those that should not be included (value set to *INVALID_CASE*.
    Duplicate cases are often left in the data and flagged as an
    *INVALID_CASE*. If your data contains all valid cases, then this
    variable can be set to all *VALID_CASE* for all cases.


Additional Variables
-----------------

Although these variables are not required for Student Growth Percentile analyses,
they are required for Student Growth Projection (i.e., Growth to Standard analyses), and/or the
visualization and reporting functionality:

-   `ACHIEVEMENT_LEVEL` The achievement or proficiency category
    associated with each observed scale score. Values in this column
    should be an *ordered factor*, and should match the assessment program
    information included in the [SGPstateData](https://github.com/CenterForAssessment/SGPstateData) object.

-   `FIRST_NAME` Student first name. A *character* or a *factor*.

-   `LAST_NAME` Student last name. A *character* or a *factor*.

-   `SCHOOL_NUMBER` Unique identifier for the school/institution in
    which a student is enrolled for the given year and content area. Either an *integer* or
    *character*.

-   `SCHOOL_NAME` Name of the school/institution in which a student is
    enrolled in a given year. Either a *factor* or *character*.

-   `DISTRICT_NUMBER` A unique identifier for the district/educational
    authority in which a student is enrolled in a given year. Either an
    *integer* or *factor*.

-   `DISTRICT_NAME` District/educational authority name in which a
    student is enrolled in a given year. Either a *factor* or *character*.

-   `STATE_ENROLLMENT_STATUS` Binary indicator of whether the student
    was continuously enrolled in the state and should be included in
    summary statistics. Indicator must be a `factor`, preferably with
    informative labels such as those in ; `Enrolled State: Yes` and
    `Enrolled State: No`.

-   `DISTRICT_ENROLLMENT_STATUS` Binary indicator of whether the student
    was continuously enrolled and should be included in district summary
    statistics. Indicator must be a `factor`, preferably with
    informative labels such as those in ; `Enrolled District: Yes` and
    `Enrolled District: No`.

-   `SCHOOL_ENROLLMENT_STATUS` Binary indicator of whether the student
    was continuously enrolled and should be included in school summary
    statistics. Indicator must be a `factor`, preferably with
    informative labels such as those in ; `Enrolled School: Yes` and
    `Enrolled School: No`.

-   `ETHNICITY` Ethnicity and other demographic variables if summarization by
    those groups is desired via summarizeSGP. 


Variable Name Lookup Table
---------------------

If a user does not wish to rename the columns in their data to match the
conventions used in the [SGP Package](https://github.com/CenterForAssessment/SGP) listed above, a variable name lookup can
be provided that cross-references names provided by the user with names used 
by the [SGP Package](https://github.com/CenterForAssessment/SGP). Numerous examples are provided in the 
[Variable Name Lookup Folder](https://github.com/CenterForAssessment/SGPstateData/tree/master/Variable_Name_Lookup)
which are embedded in the [SGP Package](https://github.com/CenterForAssessment/SGP). 


Bibliography
------------

Betebenner, D. W., VanIwaarden, A., Domingue, B., and Shang, Y. (2014). SGP: An R Package for the Calculation and Visualization of Student Growth Percentiles & Percentile Growth Trajectories.

R Development Core Team (2014). R: A language and environment for statistical computing. R Foundation for Statistical Computing, Vienna, Austria.
3-900051-07-0.
