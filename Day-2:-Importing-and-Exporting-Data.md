# CHCO R Training - DAY 2
***  
Today's training will focus on how to import and export data using RStudio. We will also spend time learning how to set-up a database connection and query the database directly from R.   
***  
 
### Schedule   
**9:00-10:45am:** [Introduction to Importing and Exporting Data](#introduction)  
**10:30-10:45am:** Break  
**10:45am-11:45am:** [Hands-on Coding Session](#practice)  
**11:45am-12:00pm:** [Review, Homework, and Closing](#review)  

***  
## Table of Contents  
  * [Introduction](#introduction)  
  * [Practice](#practice)  
  * [Review](#review)  
  * [Homework](#homework)  
  
## Introduction  
  * [Brief Review](#brief-review)  
  * [Reading & Writing Data](#reading-and-writing-data)  
  * [Database Connections](#database-connections)  

***  
### Brief Review  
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
### Reading and Writing Data  
In data science and related fields, one of the most common tasks we perform is importing data. In R, there are many ways that one can do this. Today, we will focus on the following:  
  * **[Flat Files](#flat-files):** text (.txt) and comma- or tab-delimited files  
  * **[Excel Files](#excel-files):** .xls and .xlsx files  
  * **[R Data File Formats](#r-data-file-formats):** .rds 
  * **[JSON Files](#json-files)** 
  * **[XML Files](#xml-files)**  
  * **[SAS and SPSS Files](#sas-and-spss-files)**   
  * **[Other](#other-file-types):** HTML tables and other data on the web  

The code shown below is part of an R Notebook file. Please access the code [here]() and follow along. 

#### Flat Files  

#### Excel Files  

#### R Data File Formats  

#### JSON Files  

#### XML Files  

#### SAS and SPSS Files  
  
#### Other Files Types  

 



***  
#### Database Connections  
**Resource:** [R-bloggers article](https://www.r-bloggers.com/connecting-r-to-an-oracle-database/) 
Connecting to an Oracle database using R requires that you have set-up a data source name (or DSN). A DSN is a an alias that provides the necessary information and connection details R needs to connect to a specific data database.  

To ensure everything is set-up correctly, please complete the following instructions:   
  1. Go to _Start_ and search for and open _Data Sources (ODBC)_ (left picture in image). If you have opened the correct application you should see the screen shown in the right picture in the image below:  
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step1.png)  
  
  2. Once the application is open, click _Add_ under the _User DSN_ tab. You should then be prompted to select a driver. As shown in the image below (Left), select the driver called _Oracle in OraClient 12Home1_ and click _Finish_. After clicking _Finish_ the screen shown below should pop-up (Right), please add the following information into that screen:  
      - **Data Source Name:** CLTST 
      - **TNS Service Name:** cltst. _Note, that even though a drop-down window is provided for the _TNS Service Name_ you may need to type in that window directly _cltst__  
      - **User ID:** Your CHCO ID 
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step2.png)  

 3. Once all of the information has been entered you should test the connection. If Your connection was added correctly, you should see the new _CLTST_ DNS you just added under the _User DSN_ list (as shown in Figure below).  
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step3.png)  

***  
**BREAK:** Please take a 15 minute break to stretch your legs and use the restroom. When we come back we will be jumping right into coding! 😄 👍 👩‍💻 👨‍💻   
***  
  
### Practice  
Before diving back into swirl, I'd like everyone to focus on establishing a connection to the **Clarity Test Database (CLTST)**, as described in the [Database Connections](#database-connections) section above. 

Yesterday, you were asked to complete several sub-lessons from the **"R Programming Alt"** lesson. If you were unable to finish that material, please do that before beginning the material for today's training.  

Today, you will accessing the **"R Programming Alt"** and **Getting and Cleaning Data** lessons. To do that, please enter the lines of code shown below and follow the prompt.  

```R
# start swirl
swirl() 
```   
Complete the following sub-lessons from the **"R Programming Alt"** lesson:  
  - [ ] Looking at Data  
  - [ ] Reading Tabular Data  
  - [ ] Data Manipulation  

Complete the following sub-lessons from the **"Getting and Cleaning Data"** lesson:  
  - [ ] Manipulating Data with dplyr  
  - [ ] Grouping and Chaining with dplyr  
  - [ ] Tidying Data with tidyr  
  - [ ] Dates and Times with lubridate  

Please note that after you finish each sub-lesson you will be asked "Would you like to receive credit for completing this course on Coursera.org?". Please select "No" as you are not signed up for Coursera credit. If you are interested in obtaining this credit at a later date, more information can be found [here](https://www.coursera.org/courses?languages=en&query=r+programming&userQuery=r+programming). 

***  
### Review  
Congratulations! 🎉 You have completed the second day of the R training. From today's training you should have a good understanding of the following:  
  1. How to read different kinds of data into R  
  2. How to write data created in R to your working space directory 
  3. How to set-up a database connection and query it

***  
### Homework  
It is strongly recommended that the swirl lessons listed above be completed before starting Day 3 of training.
