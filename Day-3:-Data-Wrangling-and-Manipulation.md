## CHCO R Training - DAY 3
***  
Today's training will build on what was learned during Days 1-2 and will include information on how to manipulate and analyze data using RStudio. The training is designed to provide a mix of instructor-led teaching and hands-on coding. This training provides the third day of material for a four day training. 

teach vapply/tapply, lapply and sapply
-functions
-simulating data

-introduce reproducibility
-focus on writing queries and what to do with the data
-include visualization  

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
  * [Reproducible Research](#reproducible-research) 
  * [Querying a Database](#querying-a-database)  
  * [Manipulating Query Results](#manipulating-query-results)  

***  
#### Brief Review . 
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
    * Type `str(object)` to get a detailed summary of the structure of the object . 

  - [X] **Missing Values**  

  - [X] **lapply and sapply**  
  
  - [X] **vapply and tapply**  

  - [X] **Functions**  
  

***  
#### Reproducible Research  
Talk here about SessionInfo() and also talk about Packrat and how to use it. https://rstudio.github.io/packrat/walkthrough.html 
- using gist: https://gist.github.com/
-using R dput()
-integrating GIT  

***  
#### Querying a Database  

***  
#### Manipulating Query Results  
 Complete the following sub-lessons from the **"Getting and Cleaning Data"** lesson:  
  - [ ] Manipulating Data with dplyr  
  - [ ] Grouping and Chaining with dplyr  
  - [ ] Tidying Data with tidyr  
  - [ ] Dates and Times with lubridate

***  
**BREAK:** Please take a 15 minute break to stretch your legs and use the restroom. When we come back we will be jumping right into coding! 😄 👍 👩‍💻 👨‍💻   
***  
  
### Practice  
Before diving back into swirl, I'd like everyone to focus on establishing a connection to the **Clarity Test Database (CLTST)**, as described in the [Database Connections](#database-connections) section above. 

Yesterday, you were asked to complete seven sub-lessons from the **"The R Programming Environment"** lesson. If you were unable to finish that material, please do that before beginning the material for today's training.  

Today, you will accessing the **"The R Programming Environment"** lesson. To do that, please enter the lines of code shown below and follow the prompt. 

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

Please note that after you finish each sub-lesson you will be asked "Would you like to inform someone about your successful completion of this lesson?". Please select "No". 

***  
### Review  
Congratulations! 🎉 You have completed the second day of the R training. From today's training you should have a good understanding of the following:  
  1. How to read different kinds of data into R  
  2. How to write data created in R to your working space directory 
  3. How to set-up a database connection and query it

***  
### Homework  
It is strongly recommended that the swirl lessons listed above be completed before starting Day 4 of training.
