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
-GO through swirl lesson "The R Programming Language" --> then list the order of the lessons that they should complete


***  
### Review  
Congratulations! 🎉 You have completed the first day of the R training. From today's training you should have a good understanding of the following:  
  1. Who developed R and what it is and can be used for  
  2. What RStudio is and why it's a a resource worth learning  
  3. 

***  
### Homework  
Not mandatory, but there are folks interested in getting extra experience, please complete the swirl lession called "Open Intro"


***  
#### References  
    