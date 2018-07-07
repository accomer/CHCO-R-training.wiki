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

For a review on any of the data structures that are available in R, please see [this](http://adv-r.had.co.nz/Data-structures.html) resource.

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

Before starting, there are some [tips and tricks](https://www.datacamp.com/community/tutorials/r-data-import-tutorial) that you should know. In general, when building a data set we should always avoid creating column names with spaces as this will cause errors when importing the data. Instead of adding spaces, use `_` or `.` (Try to avoid using names that contain symbols such as `?`, `$`, `%`, `^`, `&`, `*`, `(`, `)`, `-`, `#`, `?`, `,`, `<`, `>`, `/`, `|`, `\`, `[`, `]`, `{`, and `}`) if you want to have a column name that is more than a single word. Although not mandatory, it is often easier to convert missing values to `NA` prior to importing data.  

When working in RStudio you may want to remove objects (i.e. files or variables) from your working directory. To do this, you can pass the object to the `rm()` function.

**Set-up Environment and Create Data**  
Prior to beginning the tutorial we need to create some data that we can use to practice importing. To do this, we will download data directly from a bunch of free sources on the web. 
```r
# create a new directory in current working directory to write data to
dir.create("data")

# download FBI crime data (.xls)
download.file(url="https://ucr.fbi.gov/crime-in-the-u.s/2013/crime-in-the-u.s.-2013/tables/1tabledatadecoverviewpdf/table_1_crime_in_the_united_states_by_volume_and_rate_per_100000_inhabitants_1994-2013.xls/output.xls",
              destfile="data/US_crime.xls")

# download datat camp text file
download.file(url="https://s3.amazonaws.com/assets.datacamp.com/blog_assets/test.txt",destfile="data/data_camp.txt")

# download hospital recorded adverse events from California (.csv)
download.file(url="https://data.chhs.ca.gov/dataset/9638e316-763e-4f69-b827-e9aba51c1f33/resource/d08f328e-0cd9-4df4-92f2-99ae5261b50a/download/ca-oshpd-adveventhospitalizationspsi-county2005-2015q3.csv
", destfile="data/ca-oshpd-adveventhospitalizationspsi-county2005-2015q3.csv")

# download sleep data from R (.rds) - uncomment lines 27 and 29 to download data and re-comment before running Notebook (Ctrl+shift+c)
# data(sleep)
saveRDS(sleep, "data/sleep.rds")
# rm(sleep)

# download commute data (.sas7bdat)
download.file(url="http://www.principlesofeconometrics.com/sas/commute.sas7bdat",
              destfile="data/commute.sas7bdat")

# download depression data (.SPSS)
download.file(url="http://spss.allenandunwin.com.s3-website-ap-southeast-2.amazonaws.com/Files/depress.zip",
              destfile="data/despression.zip")
unzip("data/despression.zip",exdir="data")

# download data (.json)

# download data (.xml)

``` 

#### Flat Files   
When reading in tab- or comma-delimied file (`.txt` or `.csv` file) we can use some of the built-in R functions. Specifically, we can use `read.table()` or `read.csv`. Below, I have provided two examples. The first example demonstrates how to read in a text or tab-delimited file that we downloaded from [DataCamp](https://www.datacamp.com/community/tutorials/r-data-import-tutorial). The second example demonstrates how to read in a comma-delimited filed we downloaded from the state of California on [adverse event hospitalizations](https://data.chhs.ca.gov/dataset/9638e316-763e-4f69-b827-e9aba51c1f33/resource/d08f328e-0cd9-4df4-92f2-99ae5261b50a/download/ca-oshpd-adveventhospitalizationspsi-county2005-2015q3.csv).  

Prior to using the `read.table()` function, you might want to investigate the parameters that it takes. To do this, type `?read.table` into the console. You should see a bunch of helpful information in the **Viewer Console**. For both `read.table()` and `read.csv()`, the following arguments can be passed:  

Argument |                     Definition                      |
--------- | -------------------------------------------------- |
`file` | the name of the file which the data are to be read from. Each row of the table appears as one line of the file. If it does not contain an absolute path, the file name is relative to the current working directory, `getwd()`. Tilde-expansion is performed where supported. This can be a compressed file (see `file`). Alternatively, file can be a readable text-mode connection (which will be opened for reading if necessary, and if so closed (and hence destroyed) at the end of the function call). (If `stdin()` is used, the prompts for lines may be somewhat confusing. Terminate input with a blank line or an EOF signal, `Ctrl-D` on Unix and `Ctrl-Z` on Windows. Any pushback on `stdin()` will be cleared before return.) `file` can also be a complete URL. (For the supported URL schemes, see the ‘URLs’ section of the help for url.) |
`header` | a *logical* value indicating whether the file contains the names of the variables as its first line. If missing, the value is determined from the file format: header is set to `TRUE` if and only if the first row contains one fewer field than the number of columns. |
`sep`	| the field separator character. Values on each line of the file are separated by this character. If `sep = ""` (the default for `read.table`) the separator is ‘white space’, that is one or more spaces, tabs, newlines or carriage returns. |
`quote`	| the set of quoting characters. To disable quoting altogether, use quote = "". See `scan` for the behaviour on quotes embedded in quotes. Quoting is only considered for columns read as character, which is all of them unless `colClasses` is specified. |
`dec`	| the *character* used in the file for decimal points.| 
`numerals`	| *string* indicating how to convert numbers whose conversion to double precision would lose accuracy, see type.convert. Can be abbreviated. (Applies also to complex-number inputs.) |
`row.names`	| a *vector* of row names. This can be a vector giving the actual row names, or a single number giving the column of the table which contains the row names, or character string giving the name of the table column containing the row names. If there is a header and the first row contains one fewer field than the number of columns, the first column in the input is used for the row names. Otherwise if `row.names` is missing, the rows are numbered. Using `row.names = NULL` forces row numbering. Missing or `NULL` row.names generate row names that are considered to be ‘automatic’ (and not preserved by `as.matrix`). |
`col.names`	| a *vector* of optional names for the variables. The default is to use "V" followed by the column number. |
`as.is`	| the default behavior of `read.table` is to convert character variables (which are not converted to logical, numeric or complex) to factors. The variable `as.is` controls the conversion of columns not otherwise specified by `colClasses`. Its value is either a vector of logicals (values are recycled if necessary), or a vector of numeric or character indices which specify which columns should not be converted to factors. Note: to suppress all conversions including those of numeric columns, set `colClasses = "character"`. Note that `as.is` is specified per column (not per variable) and so includes the column of row names (if any) and any columns to be skipped. |
`na.strings` | a *character vector* of strings which are to be interpreted as `NA` values. Blank fields are also considered to be missing values in logical, integer, numeric and complex fields. Note that the test happens after white space is stripped from the input, so na.strings values may need their own white space stripped in advance. |
`colClasses`	| *character*: A vector of classes to be assumed for the columns. If unnamed, recycled as necessary. If named, names are matched with unspecified values being taken to be `NA`. Possible values are `NA` (the default, when type.convert is used), "NULL" (when the column is skipped), one of the atomic vector classes (logical, integer, numeric, complex, character, raw), or "factor", "Date" or "POSIXct". Otherwise there needs to be an as method (from package methods) for conversion from "character" to the specified formal `class.Note` that `colClasses` is specified per column (not per variable) and so includes the column of row names (if any). |
`nrows`	| *integer*: the maximum number of rows to read in. Negative and other invalid values are ignored. |
`skip`	| *integer*: the number of lines of the data file to skip before beginning to read data. |
`check.names`	| *logical*: If `TRUE` then the names of the variables in the data frame are checked to ensure that they are syntactically valid variable names. If necessary they are adjusted (by `make.names`) so that they are, and also to ensure that there are no duplicates. |
`fill`	| *logical*: If `TRUE` then in case the rows have unequal length, blank fields are implicitly added. See ‘Details’. |
`strip.white`	| *logical*: Used only when sep has been specified, and allows the stripping of leading and trailing white space from unquoted *character* fields (*numeric* fields are always stripped). See `scan` for further details (including the exact meaning of ‘white space’), remembering that the columns may include the row names. |
`blank.lines.skip`	| *logical*: if `TRUE` blank lines in the input are ignored. |
`comment.char`	| *character*: a character vector of length one containing a single character or an empty string. Use `""` to turn off the interpretation of comments altogether. |
`allowEscapes`	| *logical*: Should C-style escapes such as \n be processed or read verbatim (the default)? Note that if not within quotes these could be interpreted as a delimiter (but not as a comment character). For more details see `scan`. |
`flush` | *logical*: if `TRUE`, `scan` will flush to the end of the line after reading the last of the fields requested. This allows putting comments after the last field. |
`stringsAsFactor`s	| *logical*: should character vectors be converted to factors? Note that this is overridden by `as.is` and `colClasses`, both of which allow finer control. |
`fileEncoding`	| *character string*: if non-empty declares the encoding used on a file (not a connection) so the character data can be re-encoded. See the ‘Encoding’ section of the help for `file`, the ‘R Data Import/Export Manual’ and ‘Note’. |
`encoding`	| encoding to be assumed for input strings. It is used to mark character strings as known to be in Latin-1 or UTF-8 (see Encoding): it is not used to re-encode the input, but allows R to handle encoded strings in their native encoding (if one of those two). See ‘Value’ and ‘Note’. |
`text`	| *character string*: if `file` is not supplied and this is, then data are read from the value of text via a text connection. Notice that a literal string can be used to include (small) data sets within R code. |
`skipNul`	| *logical*: should nuls be skipped? |  

Any combination of these arguments can be passed the functions. Data that is read in usnig these functions results in a R `data.frame`. You can check what kind of object something is by using the `class()` function. To get additional information on an object use the `str()` function. Finally, the `head()` function can be used to view the first 5 rows of a  `vector`, `matrix`, `table`, `data.frame` or `function`. I have provided examples using these functions below.


```r
## Example 1: read in text file from DataCamp
dc_txt <- read.table("data/data_camp.txt")

# what type of object is the read in data stored as
class(dc_txt)
str(dc_txt)

# view the first few rows of the read in data
head(dc_txt)
```
  
```r
## Example 2: read in a csv file from the state of California
ca_hosp_csv <- read.csv("data/ca-oshpd-adveventhospitalizationspsi-county2005-2015q3.csv")

# what type of object is the read in data stored as
class(ca_hosp_csv)
str(ca_hosp_csv)

# view the first few rows of the read in data
head(ca_hosp_csv)

# print the column names
names(ca_hosp_csv)
```

Although we will not be going through an example, the `read.delim()` function can also be used to import tab- and comma-delimited data. This function can be particularly useful when reading in data that uses a delimiter other than a `,` or `\t`.  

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
