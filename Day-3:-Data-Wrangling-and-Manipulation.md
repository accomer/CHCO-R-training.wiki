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
  * **Workspace and Files**  
    * Type `getwd()` to determine the current working directory  
    * Type `setwd(directory)` to set your working directory   
    * Type `ls()` to view all the objects in your local workspace  
    * Type `list.files()` to all the files in your working directory  
    * Type `?list.files` to see the help page  
    * Type `dir.create(directory)` to create a directory in the current working directory  
    * Use `file.exists(file)` to check that a file exists  
    * Access information about a file by using `file.info(file)`  
    * Change the name of the file using `file.rename(file)`  
    * Type `file.remove(file)` to remove a file  
    * Type `file.copy(file)` to copy a file  
  
  * **Basic Building Blocks**  
    * Type `x <- c(1, 2, 3)` to create a vector of numbers saved to variable x  
    * Common arithmetic operators are `+`, `-`, `/`, `^`, `*`, `sqrt()`, `abs`  

  * **Sequence of Numbers**  
    * `1:20`, `seq(1, 20)`, `1:length(1:20)`, `seq(along.with = 1:20)`, or seq(1:20) creates a sequence of numbers from 1-20  
    * `rep(c(0, 1, 2), times = 10)` creates a vector that contains 10 repetitions of the vector (0, 1, 2)  
    * `rep(c(0, 1, 2), each = 10)` creates  a vector of 10 zeros, 10 ones, and 10 twos 
    * `length()` returns the number of items in a list  

  * **Vectors and Subsetting Vectors**
    * `>`, `<=`, `==` for exact equality, `!=` for inequality, `|` for or and `&` for and  
    * `paste()` concatenates vectors 
    * `x[1:10]` returns the first 10 times in x  
    * `is.na()` returns the locations of NAs in a vector  

  * **Matrices and Data Frames**  
    * `dim()` returns the dimensions as in the number of rows and columns in a matrix or data frame  
    * `class()` returns the type of data structure  
    * `matrix()` creates a matrix  
    * `data.frame()` creates a data frame  
    * `cbind()` combines columns and `rbind()` combines rows  
    * `colnames()` returns the column names of a matrix or data frame  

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
 

***  
**BREAK:** Please take a 15 minute break to stretch your legs and use the restroom. When we come back we will be jumping right into coding! 😄 👍 👩‍💻 👨‍💻   
***  
  
### Practice  
Before diving back into swirl, I'd like everyone to focus on establishing a connection to the **Clarity Test Database (CLTST)**, as described in the [Database Connections](#database-connections) section above. 

Yesterday, you were asked to complete seven sub-lessons from the **"The R Programming Environment"** lesson. If you were unable to finish that material, please do that before beginning the material for today's training.  

Today, you will accessing the **"The R Programming Environment"** lesson. To do that, please enter the lines of code shown below and follow the prompt. 

```R
# start swirl
swirl() 
```   
Complete the following sub-lessons from the **"R Programming Alt"** lesson:    
  - [ ] Looking at Data  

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

Please note that after you finish each sub-lesson you will be asked "Would you like to receive credit for completing this course on Coursera.org?". Please select "No" as you are not signed up for Coursera credit. If you are interested in obtaining this credit at a later date, more information can be found [here](https://www.coursera.org/courses?languages=en&query=r+programming&userQuery=r+programming). 

***  
### Review  
Congratulations! 🎉 You have completed the second day of the R training. From today's training you should have a good understanding of the following:  
  1. How to read different kinds of data into R  
  2. How to write data created in R to your working space directory 
  3. How to set-up a database connection and query it

***  
### Homework  
It is strongly recommended that the swirl lessons listed above be completed before starting Day 4 of training.
