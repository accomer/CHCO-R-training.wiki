## CHCO R Training - DAY 2
***  
Today's training will build on what was learned during Day 1 and will include information on how to read and write data using RStudio. The training is designed to provide a mix of instructor-led teaching and hands-on coding. This training provides the second day of material for a four day training.   

## Schedule  
**9:00-9:15am:** [Brief Review](#brief-review)  
**9:15-10:30am:** [Introduction to Data Wrangling](#introduction)  
**10:30-10:45am:** Break  
**10:45am-11:45am:** [Hands-on Coding Session](#practice)  
**11:45am-12:00pm:** [Review, Homework (optional), and Closing](#review)  

***  
## Training Material  
  * [Introduction](#introduction)  
  * [Practice](#practice)  
  * [Review](#review)  
  * [Homework](#homework)  
  
## Introduction  

### Table of Contents:  
  * [Brief Review](#brief-review) . 
  * [Reproducible Research](#reproducible-research) 
  * [Reading & Writing Data](#reading-and-writing-data)  
  * [Database Connections](#database-connections)  

***  
#### Brief Review  

***  
#### Reproducible Research  
Talk here about SessionInfo() and also talk about Packrat and how to use it. https://rstudio.github.io/packrat/walkthrough.html 
- using gist: https://gist.github.com/
-using R dput()
-integrating GIT  

***  
#### Reading and Writing Data  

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

Yesterday, you were asked to complete seven sub-lessons from the **"The R Programming Environment"** lesson. If you were unable to finish that material, please do that before beginning the material for today's training.  

Today, you will accessing the **"The R Programming Environment"** lesson. To do that, please enter the lines of code shown below and follow the prompt. 

```R
# start swirl
swirl() 
```   
After you have selected the **"The R Programming Environment"** lesson, you will see 15 different selections. Today, we will focus on completing the following lessons in this order:  
  - [ ] Looking at Data  
  - [ ] Reading Tabular Data  
  - [ ] Data Manipulation  
  - [ ] Text Manipulation Functions  
  - [ ] Regular Expressions  
  - [ ] Logic  

Please note that after you finish each sub-lesson you will be asked "Would you like to receive credit for completing this course on Coursera.org?". Please select "No" as you are not signed up for Coursera credit. If you are interested in obtaining this credit at a later date, more information can be found [here](https://www.coursera.org/courses?languages=en&query=r+programming&userQuery=r+programming). 

***  
### Review  
Congratulations! 🎉 You have completed the second day of the R training. From today's training you should have a good understanding of the following:  
  1. How to read different kinds of data into R  
  2. How to write data created in R to your working space directory 
  3. How to set-up a database connection and query it

***  
### Homework  
Not mandatory, but any of the swirl lessons listed above that are not finished during the training.

***  
#### References  
    