## CHCO R Training - DAY 3
***  
Today's training will focus on how to query a database from RStudio. We will then review how to wrangle and manipulate data using RStudio. To better understand how to manipulate your data, we are now going to review the functions available in the `tidyr` and `dplyr` packages. As with other packages we have reviewed, these packages are part of the [`tidyverse`](https://www.tidyverse.org/).    
***  
 
## Schedule  
**9:00-9:15am:** [Brief Review](#brief-review)  
**9:15-10:30am:** [Introduction to Data Wrangling and Manipulation](#introduction)  
**10:30-10:45am:** Break  
**10:45am-11:45am:** [Hands-on Coding Session](#practice)  
**11:45am-12:00pm:** [Review, Homework, and Closing](#review)  

***  
## Training Material  
  * [Introduction](#introduction)  
  * [Practice](#practice)  
  * [Review](#review)  
  * [Homework](#homework)  
  
## Introduction  

### Table of Contents:  
  * [Brief Review](#brief-review)   
  * [Querying a Database](#querying-a-database)  
  * [Manipulating Query Results](#manipulating-query-results)  

***  
#### Brief Review  
From yesterday's swirl sessions you should have learned the following (copied from the swirl lessons):  
  - [X] **Looking at Data**  
    * Type `ls()` to list the variables in your workspace  
    * Type `class(object)` to see the structure of the object  
    * Type `dim(object)` to see the number of rows and columns in a data frame, you can also use `nrow(object)` and ncol(object)` to return the same information  
    * Type `object.size(object)` to return the amount of space that the object is occupying in memory  
    * Type `names(object)` to return a character vector of the data frame column names  
    * Type 'head(object)` to preview the first 5 rows of a data frame  
    * Type 'tail(object)` to preview the last 5 rows of a data frame  
    * Type `summary(object)` to display the minimum, 1st quartile, median, mean, 3rd quartile, and maximum of all variables in a data frame  
    * Type `df$col1` returns `col1` of the data frame `df`  
    * Type `table(df$col1)` to get the counts of each level of the categorical variable `col1`  
    * Type `str(object)` to get a detailed summary of the structure of the object  

  - [X] **Missing Values**  
    * `is.na(my_data)` and `complete.cases(mydata)` returns a logical vector` to indicate the location of missing data  
    * `na.omit()` returns the object without missing values  

  - [X] **apply Functions**  
    * `apply()` takes an array or matrix as input and applies a function to the rows, columns, or both  
    * `lapply()` takes a list as input, applies a function to each element of the list, then returns a list of the same length as the original one  
    * `sapply()` takes a list as input, applies a function to each element of the list, then returns a vector of the same length as the original one 
    * `vapply()` is similar to `sapply()`, but it requires you to specify what type of data  
    * `mapply()` or multivariate apply function, is able to apply a function to multiple lists or vector arguments    
    * `rapply()` or recursive apply  function, applies a function to each element of a list recursively  
    * `tapply()` takes a list, grouping vector, and function as inputs applies the function to each level of the group and returns the aggregated solution 
  
***  
#### Querying a Database  
Today, we will use the database connection that we built [yesterday](https://github.com/accomer/CHCO-R-training/wiki/Day-2%3A-Importing-and-Exporting-Data#database-connections) to query data from the **Clarity Test Database**. In R, you use the [`DBI`](https://db.rstudio.com/dbi/) package to query relational databases. The primary function from this library that you will want to use it `DBI::dbGetQuery()`. This function takes the following arguments:  

Argument |                     Definition                      |
--------- | -------------------------------------------------- |
`conn` | A *DBIConnection object*, as returned by `dbConnect()`. |
`statement` | a *character string* containing SQL. |  


For us, the `conn` variable will be the name of the connection that you set-up yesterday. If you followed my example, then you would pass `con` in for this argument.

Let's say that we want to write a query to count the number of patients in the patient table. An example of how to do that using this function is provided below.  

```r
# load needed library
library(DBI)

# get count of patients in the patient table of the clarity schema
pat_count <- DBI::dbGetQuery(con, "SELECT COUNT(*) FROM CLARITY.patient")
pat_count
```
This is a very simple example, but the principle and base function arguments here apply, even for more advanced queries. For example, see the query below.  

```r
# load needed library
library(tibble)

# set query string to variable
demo_query <- "SELECT DISTINCT pat.pat_id, 
pat.pat_mrn_id AS mrn, 
pat.pat_last_name AS last_name, 
pat.pat_first_name AS first_name,
substr(pat.pat_middle_name,1,1) AS mid_initial, 
pat2.maiden_name AS maiden_name, 
pat.birth_date AS dob, c.name AS county,
s.name AS state, 
pat.zip AS zip, 
enc.contact_date AS encounter_date, 
floor(months_between(enc.contact_date, 
pat.birth_date)/12) AS age,

(CASE WHEN sex.abbr='oth' THEN 'o' ELSE sex.abbr END) AS sex, 

(SELECT listagg(race.name, ',') WITHIN GROUP (ORDER BY pr.line)
FROM clarity.patient_race pr, clarity.zc_patient_race race
WHERE pr.pat_id=pat.pat_id
AND race.patient_race_c=pr.patient_race_c) AS race
 
FROM clarity.pat_enc enc
INNER JOIN clarity.patient pat ON enc.pat_id=pat.pat_id
INNER JOIN clarity.patient_2 pat2 ON pat.pat_id=pat2.pat_id
LEFT OUTER JOIN clarity.zc_county c ON pat.county_c=c.county_c
INNER JOIN clarity.zc_state s ON pat.state_c=s.state_c
INNER JOIN clarity.zc_sex_2 sex ON pat.sex_c=sex.sex_2_c;"

# pass query variable to function to query database
patient_demo <- tibble::as_tibble(DBI::dbGetQuery(con, demo_query))
``` 

Alternatively, I have included a sample of code below that runs the same query in the prior example, but does this directly from the [web](https://gist.github.com/callahantiff/554615da9d65cc868adae04a79e5b373/raw/CLTST_Queries_Demographics.sql) (Specifically, the link to a raw GitHub Gist).  

```r
# parse query from GitHub Gist and save it as a variable
demo_query <- gsub(".*/  ", "",
paste0(readLines("https://gist.github.com/callahantiff/554615da9d65cc868adae04a79e5b373/raw/CLTST_Queries_Demographics.sql"),
collapse=" "))

# pass query variable to function to query database
patient_demo <- DBI::dbGetQuery(con, demo_query)
```

This [GitHub Gist](https://gist.github.com/callahantiff/554615da9d65cc868adae04a79e5b373) contains several example queries for you to examine when thinking about constructing your own queries. Specifically, it contains queries for extracting:
* [Diagnoses](https://gist.githubusercontent.com/callahantiff/554615da9d65cc868adae04a79e5b373/raw/9efe9ce39d99870cac9f06b99d90eb6a3c68fae6/CLTST_Queries_Diagnoses.sql)  
* [Flowsheet Vitals](https://gist.githubusercontent.com/callahantiff/554615da9d65cc868adae04a79e5b373/raw/9efe9ce39d99870cac9f06b99d90eb6a3c68fae6/CLTST_Queries_FlowSheet.sql)  
* [Medications](https://gist.githubusercontent.com/callahantiff/554615da9d65cc868adae04a79e5b373/raw/9efe9ce39d99870cac9f06b99d90eb6a3c68fae6/CLTST_Queries_Medications.sql)  
  

***  
#### Manipulating Query Results  
To better understand how to manipulate your data, we are now going to review the functions available in the `tidyr` and `dplyr` packages. As with other packages we have reviewed, these packages are part of the [`tidyverse`](https://www.tidyverse.org/). To help ensure that I am covering the most relevant information on these topics, we will expand on information that was introduced in the [**Getting and Cleaning Data**](https://github.com/swirldev/swirl_courses/tree/master/Getting_and_Cleaning_Data) swirl lesson.  

**Manipulating Data with `dplyr`**  
`dplyr` is a fast and powerful R package written by Hadley Wickham and Romain Francois. The handy thing about this package is that it has been designed in such a way that a few tools can be applied to data frames, data tables, databases and multidimensional arrays. The first function from this library that you will be introduced to is `dplyr::tbl_df`. This function creates a `tibble`, which is similar to a `data.frame`, but has additional features that make them easier to use.    

From the "Introduction to dplyr" vignette written by the package authors, "The dplyr philosophy is to have small functions that each do one thing well." `dplyr` supplies several key functions that cover most data manipulation tasks: `select()`, `filter()`, `arrange()`, `mutate()`, `summarize()`, and `group_by()`. To explore what each of these functions do, use the `?select` command. A brief synopsis of each of these functions is provided below.   
  * `select()` - this function works the same way as it does when querying a relational database  
```r
# convert R dataset `iris` to a `tibble::as_tibble` and select columns that are related to flower petals
iris %>% tibble::as_tibble() %>% dplyr::select(starts_with("Petal"))
``` 
  * `filter()` - this function works to filter a `tbl_df` by certain values of a variable  
```r
# select rows with a sepal length greater than 3
iris %>% tibble::as_tibble() %>% dplyr::filter(Sepal.Length > 3.0)
```     
  * `arrange()` - puts variables it gets passed into ascending order. Passing `desc()` to this function sorts a variable's values in descending order   
```r
# arrange tibble by species
iris %>% tibble::as_tibble() %>% dplyr::arrange(Species)
```    
  * `mutate()` - adds a new variable to a `tbl_df`, while preserving the existing variables  
```r
# add a new column which contains the sepal length*2
iris %>% tibble::as_tibble() %>% dplyr::mutate(
  Sepal.Length2 = Sepal.Length * 2
)
```   
  * `summarize()` - is an aggregation function that works best when applied to grouped data  
```r
# return the average petal length
iris %>% tibble::as_tibble() %>%
    dplyr::summarise(mean = mean(Petal.Length), n = n())

# return the average petal length by species
iris %>% tibble::as_tibble() %>%
    dplyr::group_by(Species) %>%
    dplyr::summarise(mean = mean(Petal.Length))
```      
  * `group_by()` - is an aggregation function that works best when applied to grouped data  
```r
# return the average petal length by species
iris %>% tibble::as_tibble() %>%
    dplyr::group_by(Species) %>%
    dplyr::summarise(mean = mean(Petal.Length))
``` 

For additional information, I highly recommend completing the `swirl` **Getting and Cleaning Data** lesson.

**Tidying Data with `tidyr`**  
The author of `tidyr`, Hadley Wickham wrote a great paper on tidying data called ['Tidy Data'](http://vita.had.co.nz/papers/tidy-data.pdf). I highly recommend this paper for anyone wanting to commit to using R for Data Science. From the `swirl()` lesson, "Tidy data is formatted in a standard way that facilitates exploration and analysis and works seamlessly with other tidy data tools".  

Tidy data satisfies three conditions:  
  1. Each variable forms a column  
  2. Each observation forms a row  
  3. Each type of observational unit forms a table 

To help meet these conditions, the `tidyr` package includes several helpful functions:  
  * `gather()` - collapses multiple columns into key-value pairs   
```r
# create a tibble
stocks <- tibble::tibble(
    time = as.Date('2009-01-01') + 0:9,
    X = rnorm(10, 0, 1),
    Y = rnorm(10, 0, 2),
    Z = rnorm(10, 0, 4)
)

# convert columns to variables with specific headings
stocks %>% tidyr::gather(stock, price, -time)
``` 
  * `separate()` - can take a single column and split it into multiple new columns 
```r
# create a tibble
df <- tibble::tibble(x = c(NA, "a.b", "a.d", "b.c"))

# split data frame columns by the first letter
df %>% tidyr::separate(x, c("A", "B"))
```  
  * `spread()` - applies a key-value pair across multiple columns  
```r
# create a new tibble
stocks <- tibble::tibble(
  time = as.Date('2009-01-01') + 0:9,
  X = rnorm(10, 0, 1),
  Y = rnorm(10, 0, 2),
  Z = rnorm(10, 0, 4)
)

# label variables and remove the third column
stocksm <- stocks %>% tidyr::gather(stock, price, -time)

# reverse what gather did
stocksm %>% tidyr::spread(stock, price)
``` 
 
For additional information, I highly recommend completing the `swirl` **Getting and Cleaning Data** lesson.  

**Dates and Times with `lubridate`**    
The `lubridate` R package was created by Garrett Grolemund and Hadley Wickham. According to the authors, "lubridate has a consistent, memorable syntax, that makes working with dates fun instead of frustrating." Today, I am going to show you how the `lubridate` package can make it easier to process dates and times in R. Below, you will find a list of the most helpful functions from this packages.  
  * `lubridate::today()` - prints today's date  
  * `lubridate::year(date)` - prints the year from a date 
  * `lubridate::month(date)` - prints the month from a date  
  * `lubridate::day(date)` - prints the day from a date  
  * `lubridate::wday(date)` - prints the day of the week, where 1 = Sunday, 2 = Monday, 3 = Tuesday, 4 = Wednesday, 5 = Thursday, 6 = Friday, and 7 = Saturday   
  * `lubridate::now()` returns the date and time right now  
  * `lubridate::hour(datetime)` returns the hours of a datetime variable  
  * `lubridate::minute(datetime)` returns the minutes of a datetime variable  
  * `lubridate::second(datetime)` returns the seconds of a datetime variable    

For additional information, I highly recommend completing the `swirl` **Getting and Cleaning Data** lesson.  

*** 
**BREAK:** Please take a 15 minute break to stretch your legs and use the restroom. When we come back we will be jumping right into coding! 😄 👍 👩‍💻 👨‍💻   
***  
  
### Practice  
Yesterday, you were asked to complete five sub-lessons from the **"The R Programming Environment Alt"** lesson. If you were unable to finish that material, please do that before beginning the material for today's training.  

Today, you will accessing the **"Data Analysis"** and **"Exploratory Analysis"** lessons. To do that, please enter the lines of code shown below and follow the prompt. 

```R
# start swirl
library(swirl)
swirl() 
```   
Complete the following sub-lessons from the **"Data Analysis"** lesson:
  - [ ] Central Tendency  
  - [ ] Dispersion 
  - [ ] Data Visualization  

Complete the following sub-lessons from the **"Exploratory Analysis"** lesson:
  - [ ] Principles of Analytic Graphs
  - [ ] GGPlot2 Part1  
  - [ ] GGPlot2 Part2     
  - [ ] Graphics Devices in R  
  - [ ] Base Plotting System  
  - [ ] Plotting Systems
  - [ ] Exploratory Graphs  

Please note that after you finish each sub-lesson you might be asked:  
  * "Would you like to receive credit for completing this course on Coursera.org?". Please select "No" as you are not signed up for Coursera credit. If you are interested in obtaining this credit at a later date, more information can be found [here](https://www.coursera.org/courses?languages=en&query=r+programming&userQuery=r+programming).  
 * "Would you like to inform someone about your successful completion of this lesson?". Please select "No".   

***  
### Review  
Congratulations! 🎉 You have completed the third day of training. From today's training you should have a good understanding of the following:  
  1. How to query an Oracle database using an established connection from RStudio    
  2. How to manipulate data using [`tidyverse`](https://www.tidyverse.org/) functions  
  3. How to work with date and time variables       

***  
### Homework  
It is strongly recommended that the swirl lessons listed above be completed before starting Day 4 of training.
