Need to fill in what this day is about...  

### Connecting to an Oracle Database
**Resource:** [R-bloggers article](https://www.r-bloggers.com/connecting-r-to-an-oracle-database/) 
Connecting to an Oracle database using R requires that you have set-up a data source name (or DSN). A DSN is a an alias that provides the necessary information and connection details R needs to connect to a specific data database.  

To ensure everything is set-up correctly, please complete the following instructions:   
  1. Go to _Start_ and search for and open _Data Sources (ODBC)_ (left picture in image). If you have opened the correct application you should see the screen shown in the right picture in the image below:  
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step1.png)  
  
  2. Once the application is open:  
    * click _Add_ under the _User DSN_ tab.  
    * You should then be prompted to select a driver. As shown in the image below (Left), select the driver called _Oracle in OraClient 12Home1_ and click _Finish_. After clicking _Finish_ the screen shown below should pop-up.  
    * As shown in the image (Middle), please add:  
      - Data Source Name: CLTST . 
      - TNS Service Name: cltst. Note, that even though a drop-down window is provided for the _TNS Service Name_ you may need to type in that window directly _cltst_.  
      - User ID: username . 
    * Once all of the information has been entered you should test the connection. If the test is successful, you should see a window like shown in the figure below (Right) . 
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step2.png) . 

 3. Your connection was added correctly if you can see the new DNS you just added in the User DSN list (ashown in Figure below).  
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step3.png) .  
      
