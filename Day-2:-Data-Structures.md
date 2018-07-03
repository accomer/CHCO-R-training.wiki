Need to fill in what this day is about...  



#### Reproducible Projects and Code  
Talk here about SessionInfo() and also talk about Packrat and how to use it. https://rstudio.github.io/packrat/walkthrough.html 
- using gist: https://gist.github.com/
-using R dput()
-integrating GIT
***

### Connecting to an Oracle Database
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
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step3.png) . 

***     