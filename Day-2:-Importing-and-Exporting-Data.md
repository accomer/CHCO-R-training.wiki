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
  - [X] **Workspace and Files**  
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
  
  - [X] **Basic Building Blocks**  
    * Type `x <- c(1, 2, 3)` to create a vector of numbers saved to variable x  
    * Common arithmetic operators are `+`, `-`, `/`, `^`, `*`, `sqrt()`, `abs`  
    * Type the name of any variable or data object to print it      

  - [X] **Sequence of Numbers**  
    * `1:20`, `seq(1, 20)`, `1:length(1:20)`, `seq(along.with = 1:20)`, or `seq(1:20)` creates a sequence of numbers from 1-20 . 
    * `rep(c(0, 1, 2), times = 10)` creates a vector that contains 10 repetitions of the vector `(0, 1, 2)`  
    * `rep(c(0, 1, 2), each = 10)` creates a vector of 10 zeros, 10 ones, and 10 twos  
    * `length(variable)` returns the number of items in a list 

  - [X] **Logic** 
    * `>`, `<=`, `==` for exact equality, `!=` for inequality, `|` for or and `&` for and  

  - [X] **Vectors**  
    * Logical vectors can contain the values `TRUE`, `FALSE`, and `NA`  
    * `num_vect <- c(0.5, 55, -10, 6)` creates a vector of numbers  
    * `charc_vect <- c(my_char, "your_name_here")` creates a vector of characters  
    * `paste(my_char, collapse = " ")` is used to collapse the words in the vector so they almost form a sentence  

  - [X] **Subsetting Vectors** 
    * `paste()` concatenates vectors 
    * `x[1:10]` returns the first 10 times in x  
    * `is.na()` returns the locations of NAs in a vector  

  - [X] **Matrices and Data Frames**  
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
  * **[Flat Files](#flat-files):** text (`.txt`) and comma- or tab-delimited files  
  * **[Excel Files](#excel-files):** `.xls` and `.xlsx` files  
  * **[SAS and SPSS Files](#sas-and-spss-files)**   
  * **[XML Files](#xml-files)**  
  * **[JSON Files](#json-files)**   
  * **[R Data File Formats](#r-data-file-formats):** `.rds`  

The code shown below is part of an R Notebook file. Please access the code via [GitHub Gist](https://gist.github.com/callahantiff/b2b1e14efcf86ac90c5bdb2414f399ec) and follow along.  

**Tips and Tricks**  
  * Before starting, there are some [helpful hints](https://www.datacamp.com/community/tutorials/r-data-import-tutorial) that you should know. In general, when building a data set we should always avoid creating column names with spaces as this will cause errors when importing the data. Instead of adding spaces, use `_` or `.` (try to avoid using names that contain symbols such as `?`, `$`, `%`, `^`, `&`, `*`, `(`, `)`, `-`, `#`, `?`, `,`, `<`, `>`, `/`, `|`, `\`, `[`, `]`, `{`, and `}`) if you want to have a column name that is more than a single word. Although not mandatory, it is often easier to convert missing values to `NA` prior to importing data.  
  * You can check what kind of object something is by using the `class()` function. To get additional information on an object use the `str()` function. The `head()` function can be used to view the first 5 rows of a  `vector`, `matrix`, `table`, `data.frame` or `function`. Finally, the `class()` function is used to return the column names of a data frame. I have provided examples using these functions below.  
  * When working in RStudio you may want to remove objects (i.e. files or variables) from your working directory. To do this, you can pass the object to the `rm()` function.  

#### Set-up Environment  
##### Create Data  
Prior to beginning the tutorial we need to create some data that we can use to practice importing. To do this, we will download data directly from a bunch of free sources on the web. 

```r
# create a new directory in current working directory to write data to
dir.create("data")

download.file(url="https://ucr.fbi.gov/crime-in-the-u.s/2013/crime-in-the-u.s.-2013/tables/1tabledatadecoverviewpdf/table_1_crime_in_the_united_states_by_volume_and_rate_per_100000_inhabitants_1994-2013.xls/output.xls",
              destfile="data/US_crime.xls", mode = 'wb')

# download datat camp text file
download.file(url="https://s3.amazonaws.com/assets.datacamp.com/blog_assets/test.txt",destfile="data/data_camp.txt", mode = 'wb')

# download hospital recorded adverse events from California (.csv)
download.file(url="https://data.chhs.ca.gov/dataset/9638e316-763e-4f69-b827-e9aba51c1f33/resource/d08f328e-0cd9-4df4-92f2-99ae5261b50a/download/ca-oshpd-adveventhospitalizationspsi-county2005-2015q3.csv", destfile="data/ca-oshpd-adveventhospitalizationspsi-county2005-2015q3.csv",
              mode = 'wb')

# download data from R (.rds) - uncomment "data(AirPassengers)" to download data and re-comment before running Notebook (Ctrl+shift+c)
# data(AirPassengers)
saveRDS(AirPassengers, "data/AirPassengers.rds")

# download commute data (.sas7bdat)
download.file(url="http://www.principlesofeconometrics.com/sas/commute.sas7bdat",
              destfile="data/commute.sas7bdat", mode = 'wb')

# download depression data (.SPSS)
download.file(url="http://spss.allenandunwin.com.s3-website-ap-southeast-2.amazonaws.com/Files/depress.zip", destfile="data/despression.zip",
              mode = 'wb')
unzip("data/despression.zip",exdir="data")
file.remove("data/despression.zip")

# download data from data.gov on consumer complaints (.json)
download.file(url="http://data.consumerfinance.gov/api/views.json",
              destfile="data/consumer_complaint.json",
              mode = 'wb')

# download data from GGobi on olives (.xml)
download.file(url="http://www.ggobi.org/book/data/olive.xml",
              destfile="data/olive.xml",
              mode = 'wb')
```
  
##### Install Packages  
Lucky for us, most of the libraries that we need for reading in data are available as part of the  [`tidyverse`](https://www.tidyverse.org/). The `tidyverse` are a set of R packages that have been specifically designed for data science. Please see this [website](https://www.tidyverse.org/packages/) for a list of packages that are available. 

```r
# check if you already installed the package
if(!any(grepl("tidyverse", installed.packages()))){
  install.packages("tidyverse")
  library(tidyverse)
} else {
  library(tidyverse)
}
```  


#### Flat Files  
##### Importing Data  
When reading in flat files like tab- or comma-delimited file (`.txt` or `.csv`) files, we can use several different functions, as written on the [`readr`](https://readr.tidyverse.org/) website:  
  * `read_csv()`: comma separated (CSV) files  
  * `read_tsv()`: tab separated files  
  * `read_delim()`: general delimited files  
  * `read_fwf()`: fixed width files  
  * `read_table()`: tabular files where columns are separated by white-space  
  * `read_log()`: web log files  
  
For each of these functions, the imported data will be returned as a [`tibble`](https://cran.r-project.org/web/packages/tibble/vignettes/tibble.html), which is essentially the same thing as an R `data.frame`.  

Prior to using the `readr::read_table()` function, you might want to investigate the parameters that it takes. To do this, type `?readr::read_table()` into the console. You should see a bunch of helpful information in the **Viewer Console**. The following arguments can be passed to this function:  

Argument |                     Definition                      |
--------- | -------------------------------------------------- |
`file` | Either a path to a file, a connection, or literal data (either a single string or a raw vector). |
`col_names` | Either `TRUE`, `FALSE` or a *character vector* of column names. If `TRUE`, the first row of the input will be used as the column names, and will not be included in the data frame. If `FALSE`, column names will be generated automatically: `X1`, `X2`, `X3` etc. If `col_names` is a *character vector*, the values will be used as the names of the columns, and the first row of the input will be read into the first row of the output data frame. Missing (`NA`) column names will generate a warning, and be filled in with dummy names `X1`, `X2` etc. Duplicate column names will generate a warning and be made unique with a numeric prefix. |
`col_types` | One of `NULL`, a `cols()` specification, or a *string*. See `vignette("column-types")` for more details. If `NULL`, all column types will be imputed from the first 1000 rows on the input. This is convenient (and fast), but not robust. If the imputation fails, you'll need to supply the correct types yourself. If a column specification created by `cols()`, it must contain one column specification for each column. If you only want to read a subset of the columns, use `cols_only()`. Alternatively, you can use a compact string representation where each character represents one column: `c = character`, `i = integer`, `n = number`, `d = double`, `l = logical`, `D = date`, `T = date time`, `t = time`, `? = guess`, or `_/-` to skip the column. |
`locale` | The `locale` controls defaults that vary from place to place. The default locale is US-centric (like R), but you can use `locale()` to create your own locale that controls things like the default time zone, encoding, decimal mark, big mark, and day/month names. |
`na` | *Character vector* of strings to use for missing values. Set this option to `character()` to indicate no missing values. |
`skip` | Number of lines to skip before reading data. |
`n_max` | Maximum number of records to read. |
`guess_max` | Maximum number of records to use for guessing column types. |
`progress` | Display a progress bar? By default it will only display in an interactive session and not while knitting a document. The display is updated every 50,000 values and will only display if estimated reading time is 5 seconds or more. The automatic progress bar can be disabled by setting option `readr.show_progress` to `FALSE`. |
`comment` | A string used to identify comments. Any text after the comment characters will be silently ignored. |  

Below, I have provided two examples. The first example demonstrates how to read in a text or tab-delimited file that we downloaded from [DataCamp](https://www.datacamp.com/community/tutorials/r-data-import-tutorial).  

```r
## Example 1: read in text file from DataCamp
dc_txt <- readr::read_table("data/data_camp.txt", col_names = FALSE)
dc_txt

# what type of object is the read in data stored as
class(dc_txt)

# view the structure of the read in data object
str(dc_txt)

# view the first few rows of the read in data
head(dc_txt)
```
The second example demonstrates how to read in a comma-delimited filed we downloaded from the state of California on [adverse event hospitalizations](https://data.chhs.ca.gov/dataset/9638e316-763e-4f69-b827-e9aba51c1f33/resource/d08f328e-0cd9-4df4-92f2-99ae5261b50a/download/ca-oshpd-adveventhospitalizationspsi-county2005-2015q3.csv).  

```r
## Example 2: read in a csv file from the state of California
ca_hosp_csv <- readr::read_csv("data/ca-oshpd-adveventhospitalizationspsi-county2005-2015q3.csv")

# view the structure of the read in data object
str(ca_hosp_csv)
```

Although we will not be going through an example, the `readr::read_delim()` function can also be used to import tab- and comma-delimited data. This function can be particularly useful when reading in data that uses a delimiter other than a `,` or `\t`.  

##### Exporting Data  
To export a flat file, we can use the `read.table()` function. To investigate the parameters this function takes, type `?read.table()` into the console. You should see a bunch of helpful information in the **Viewer Console**. The following arguments can be passed to this function:  

Argument |                     Definition                      |
--------- | -------------------------------------------------- |
`x` | the object to be written, preferably a *matrix* or *data frame*. If not, it is attempted to coerce `x` to a data frame. |
`file` | either a *character string* naming a file or a connection open for writing. `""` indicates output to the console. |
`append` | *logical*. Only relevant if file is a character string. If `TRUE`, the output is appended to the file. If `FALSE`, any existing file of the name is destroyed. |
`quote` | a *logical value* (`TRUE` or `FALSE`) or a *numeric vector*. If `TRUE`, any character or factor columns will be surrounded by double quotes. If a *numeric vector*, its elements are taken as the indices of columns to quote. In both cases, row and column names are quoted if they are written. If `FALSE`, nothing is quoted. |
`sep`	| the field separator string. Values within each row of `x` are separated by this string. |
`eol` | the *character(s)* to print at the end of each line (row). For example, `eol = "\r\n"` will produce Windows' line endings on a Unix-alike OS, and `eol = "\r"` will produce files as expected by Excel:mac 2004. |
`na` | the string to use for missing values in the data. |
`dec` | the *string* to use for decimal points in numeric or complex columns: must be a single character. |
`row.names` | either a *logical value* indicating whether the row names of `x` are to be written along with `x`, or a *character vector* of row names to be written. |
`col.names`	| either a *logical value* indicating whether the column names of `x` are to be written along with `x`, or a *character vector* of column names to be written. See the section on ‘CSV files’ for the meaning of `col.names = NA`. |
`qmethod` | a *character string* specifying how to deal with embedded double quote characters when quoting strings. Must be one of "escape" (default for `write.table`), in which case the quote character is escaped in C style by a backslash, or "double" (default for `write.csv` and `write.csv2`), in which case it is doubled. You can specify just the initial letter. |
`fileEncoding` | *character string*: if non-empty declares the encoding to be used on a file (not a connection) so the character data can be re-encoded as they are written. See `file`. |  

We will now write the first flat text file we read in to disc using the following code.  
```r
# write data from example 1 to disc
write.table(dc_txt,
            "data/data_camp_out.txt",
            quote=FALSE,
            row.names = FALSE)

# write data from example 2 to disc
write.csv(ca_hosp_csv,
          "data/ca-oshpd-adveventhospitalizationspsi-county2005-2015q3_out.csv",
          quote=FALSE,
          row.names = FALSE)
```  
  


#### Excel Files  
##### Importing Data  
When importing Excel files that are not comma-delimited (i.e. .xlsx or .xls), we can use the [`readxl`](https://readxl.tidyverse.org/) package. The parameters that can be passed when reading in data using `readxl::read_excel()` include:  

Argument |                     Definition                      |
-------- | --------------------------------------------------- |
`path` | Path to the xls/xlsx file. |
`sheet` |	Sheet to read. Either a *string* (the name of a sheet), or an *integer* (the position of the sheet). Ignored if the sheet is specified via `range`. If neither argument specifies the sheet, defaults to the first sheet. |
`range` |	A *cell range* to read from, as described in cell-specification. Includes typical Excel ranges like "B3:D87", possibly including the sheet name like "Budget!B2:G14", and more. Interpreted strictly, even if the range forces the inclusion of leading or trailing empty rows or columns. Takes precedence over `skip`, `n_max` and `sheet`. |
`col_names`	| `TRUE` to use the first row as column names, `FALSE` to get default names, or a *character vector* giving a name for each column. If user provides `col_types` as a vector, `col_names` can have one entry per column, i.e. have the same length as `col_types`, or one entry per unskipped column. |
`col_types`	| Either `NULL` to guess all from the spreadsheet or a *character vector* containing one entry per column from these options: "skip", "guess", "logical", "numeric", "date", "text" or "list". If exactly one `col_type` is specified, it will be recycled. The content of a cell in a skipped column is never read and that column will not appear in the data frame output. A list cell loads a column as a list of length 1 vectors, which are typed using the type guessing logic from `col_types = NULL`, but on a cell-by-cell basis. |
`na` | *Character vector* of strings to interpret as missing values. By default, `readxl` treats blank cells as missing data. |
`trim_ws` |	Should leading and trailing whitespace be trimmed? |
`skip` | Minimum number of rows to skip before reading anything, be it column names or data. Leading empty rows are automatically skipped, so this is a lower bound. Ignored if `range` is given. |
`n_max` |	Maximum number of data rows to read. Trailing empty rows are automatically skipped, so this is an upper bound on the number of rows in the returned tibble. Ignored if range is given. |
`guess_max` |	Maximum number of data rows to use for guessing column types. | 

Using the function described above, we will read in crime data from the FBI. Notice how we use the `skip` argument below to ensure that the correct column names are used (i.e. that we ignored the note that is included at the beginning of the file).

```r
# example 3: read in a xls file of FBI crime data
fbi_crime_xls <- readxl::read_excel("data/US_crime.xls", sheet = 1, col_names = TRUE, skip = 3)

# view the structure of the read in data object
str(fbi_crime_xls)
```  

##### Exporting Data  
To export a flat file, we can use the `openxlsx::write.xlsx()` function. To investigate the parameters this function takes, type `?openxlsx::write.xlsx()` into the console. You should see a bunch of helpful information in the **Viewer Console**. The following arguments can be passed to this function:  

Argument |                     Definition                      |
--------- | -------------------------------------------------- |
`x` |	object or a list of objects that can be handled by writeData to write to file. |
`file` |	xlsx file name. | 
`asTable` |	write using writeDataTable as opposed to `writeData`. | 
`startCol` | A *vector* specifying the starting column(s) to write df. |
`startRow` | A *vector* specifying the starting row(s) to write df. |
`xy` | An alternative to specifying `startCol` and `startRow` individually. A vector of the form `c(startCol, startRow)`. |
`colNames` | If `TRUE`, column names of `x` are written. |
`rowNames` | If `TRUE`, row names of `x` are written. |
`headerStyle` | Custom style to apply to column names. |
`borders` | Either "surrounding", "columns" or "rows" or `NULL`. If "surrounding", a border is drawn around the data. If "rows", a surrounding border is drawn a border around each row. If "columns", a surrounding border is drawn with a border between each column. If "all" all cell borders are drawn. |
`borderColour` | Colour of cell border. |
`borderStyle` | Border line style. |
`keepNA` | If `TRUE`, `NA` values are converted to #N/A in Excel else `NA` cells will be empty. Defaults to `FALSE`. |

We will now write the Excel file we read in to disc using the following code.  
```r
# install and load needed package
if(!any(grepl("openxlsx", installed.packages()))){
  install.packages("openxlsx")
  library(openxlsx)
} else {
  library(openxlsx)
}

# write data from example 3 to disc
openxlsx::write.xlsx(fbi_crime_xls,
                     "data/US_crime_out.xls",
                     rowNames = FALSE)
```  


#### SAS and SPSS Files  
When importing a SAS or SPSS file, we can use the [`haven`](https://haven.tidyverse.org/) package.    

**SAS Data Files**  
###### Importing Data  
The parameters that can be passed when reading in data using `haven::read_sas()` include:  

Argument |                     Definition                      |
-------- | --------------------------------------------------- |
`data_file`, `catalog_file` | Path to data and catalog files. The files are processed with `readr::datasource()`. |
`encoding`, `catalog_encoding` | The character encoding used for the `data_file` and `catalog_encoding` respectively. A value of `NULL` uses the encoding specified in the file; use this argument to override it if it is incorrect. |
`cols_only` |	A *character vector* giving an experimental way to read in only specified columns. |
`data` | Data frame to write. |
`path` | Path to file where the data will be written. |

Using the function described above, we will read in commuting data. Notice that when using `str()` to view the data you get the same information as was provided when reading in flat files and Excel files. In addition to that information, you also get labels for each of the variables.

```r
# example 4: read in a SAS file of commuting data
comm_sas <- haven::read_sas("data/commute.sas7bdat")

# view the structure of the read in data object
str(comm_sas)
```  

##### Exporting Data  
To export a SAS file, we can use the `haven::write_sas()` function. To investigate the parameters this function takes, type `?haven::write_sas()` into the console. You should see a bunch of helpful information in the **Viewer Console**. The following arguments can be passed to this function:  

Argument |                     Definition                      |
--------- | -------------------------------------------------- |
`data_file`, `catalog_file` | Path to data and catalog files. The files are processed with `readr::datasource()`. |
`encoding`, `catalog_encoding` | 	The character encoding used for the `data_file` and `catalog_encoding` respectively. A value of `NULL` uses the encoding specified in the file; use this argument to override it if it is incorrect. |
`cols_only`	| A *character vector* giving an experimental way to read in only specified columns. |
`data` | *Data frame* to write. |
`path` | Path to file where the data will be written. | 

We will now write the SAS file we read in to disc using the following code.  
```{r}
# write data from example 4 to disc
haven::write_sas(comm_sas, "data/commute_out.sas7bdat")
```  


**SPSS Data Files**  
##### Importing Data    
The parameters that can be passed when reading in data using `haven::read_spss()` include:  

Argument |                     Definition                      |
-------- | --------------------------------------------------- |
`file` | Either a path to a file, a connection, or literal data (either a single string or a raw vector). Files ending in `.gz`, `.bz2`, `.xz`, or `.zip` will be automatically uncompressed. Files starting with `http://`, `https://`, `ftp://`, or `ftps://` will be automatically downloaded. Remote `gz` files can also be automatically downloaded and decompressed. Literal data is most useful for examples and tests. It must contain at least one new line to be recognised as data (instead of a path). |
`encoding` | The *character encoding* used for the file. The default, `NULL`, use the encoding specified in the file, but sometimes this value is incorrect and it is useful to be able to override it. |
`user_na` |	If `TRUE` variables with user defined missing will be read into `labelled_spss()` objects. If `FALSE`, the default, user-defined missings will be converted to `NA`. |
`data` | Data frame to write. |
`path` | Path to a file where the data will be written. |
`compress` | If `TRUE`, will compress the file, resulting in a `.zsav` file. |

Using the function described above, we will read in commuting data. Notice that when using `str()` to view the data you get the same information as was provided when reading in flat files and Excel Files. In addition to that information, you also get labels for each of the variables.  

```r
# example 5: read in a SAS file of commuting data
depress_sav <- haven::read_sav("data/depress.sav")

# view the structure of the read in data object
str(depress_sav)
```  

##### Exporting Data  
To export a SPSS file, we can use the `haven::write_sav()` function. To investigate the parameters this function takes, type `?haven::write_sav()` into the console. You should see a bunch of helpful information in the **Viewer Console**. The following arguments can be passed to this function:  

Argument |                     Definition                      |
--------- | -------------------------------------------------- |
`file` | Either a path to a file, a connection, or literal data (either a single string or a raw vector). Files ending in `.gz`, `.bz2`, `.xz`, or `.zip` will be automatically uncompressed. Files starting with `http://`, `https://`, `ftp://`, or `ftps://` will be automatically downloaded. Remote `gz` files can also be automatically downloaded and decompressed. Literal data is most useful for examples and tests. It must contain at least one new line to be recognised as data (instead of a path). |
`encoding` | The *character encoding* used for the file. The default, `NULL`, use the encoding specified in the file, but sometimes this value is incorrect and it is useful to be able to override it. |
`user_na` |	If `TRUE` variables with user defined missing will be read into `labelled_spss()` objects. If `FALSE`, the default, user-defined missings will be converted to `NA`. |
`data` | *Data frame* to write. |
`path` | Path to a file where the data will be written. |
`compress` | If `TRUE`, will compress the file, resulting in a `.zsav` file. | 

We will now write the SAS file we read in to disc using the following code.  
```r
# write data from example 4 to disc
haven::write_sav(depress_sav, "data/depress_out.sav")
```  


#### XML Files  
##### Importing Data    
When importing XML files we can use the [`xml2`](https://github.com/r-lib/xml2) package. The parameters that can be passed when reading in data using `xml2::read_xml()` include:  

Argument |                     Definition                      |
-------- | --------------------------------------------------- |
`x` |	A *string*, a connection, or a raw vector. A *string* can be either a path, a url or literal xml. Urls will be converted into connections either using `base::url` or, if installed, `curl::curl`. Local paths ending in `.gz`, `.bz2`, `.xz`, `.zip` will be automatically uncompressed. If a connection, the complete connection is read into a raw vector before being parsed. |
`encoding` | Specify a default encoding for the document. Unless otherwise specified XML documents are assumed to be in `UTF-8` or `UTF-16`. If the document is not `UTF-8/16`, and lacks an explicit encoding directive, this allows you to supply a default. |
`as_html` | Optionally parse an xml file as if it's html. |
`options` | Set parsing options for the libxml2 parser. |
`base_url` | When loading from a connection, raw vector or literal html/xml, this allows you to specify a base url for the document. Base urls are used to turn relative urls into absolute urls. |
`n` | If file is a connection, the number of bytes to read per iteration. Defaults to 64kb. |
`verbose` | When reading from a slow connection, this prints some output on every iteration so you know its working. |  

Using the function described above, we will import olive data from the [GGobi Book](http://www.ggobi.org/book/).

```r
# example 6: read in a XML file of olive data
olive_xml <- xml2::read_xml("data/olive.xml")

# get all the <record>s
recs <- xml2::xml_find_all(olive_xml, "//record")

# get column names from the two variable descriptions
cols <- xml2::xml_attr(xml2::xml_find_all(olive_xml,
                                          "//data/variables/*[self::categoricalvariable or self::realvariable]"), "name")

# this converts each set of <record> columns to a data frame after first converting each row to numeric and assigning names to each column
olive_xml_dat <- tibble::as_tibble(do.call(rbind, 
                                           lapply(strsplit(trimws(xml2::xml_text(recs)), 
                                                           "\ +"), 
                                                  function(x) {
                                                    data.frame(rbind(setNames(as.numeric(x),cols)))
                                                    })))

# then assign the area name column to the tibble
olive_xml_dat$area_name <- trimws(xml2::xml_attr(recs, "label"))

# view the structure of the read in data object
str(olive_xml_dat)
``` 
 
##### Exporting Data    
To export a XML file, we can use the `xml2::write_xml` function. To investigate the parameters this function takes, type `?xml2::write_xml` into the console. You should see a bunch of helpful information in the **Viewer Console**. The following arguments can be passed to this function:  

Argument |                     Definition                      |
--------- | -------------------------------------------------- |
`x` | A document or node to write to disk. It's not possible to save nodesets containing more than one node. |
`file` | Path to file or connection to write to. |

We will now write the XML file we read in to disc using the following code. 
 
```r
# write data from example 6 to disc
xml2::write_xml(olive_xml, "data/olive_out.xml")
```
   


#### JSON Files  
##### Importing Data   
When importing JSON files we can use the [`jsonlite`](https://github.com/jeroen/jsonlite#jsonlite) package. The parameters that can be passed when reading in data using `jsonlite::fromJSON()` include:  

Argument |                     Definition                      |
-------- | --------------------------------------------------- |
`txt` | a *JSON string*, *URL* or *file* |
`simplifyVector` | 	coerce JSON arrays containing only primitives into an atomic vector |
`simplifyDataFrame` | coerce JSON arrays containing only records (JSON objects) into a data frame |
`simplifyMatrix` | 	coerce JSON arrays containing vectors of equal mode and dimension into matrix or array |
`flatten` |	automatically flatten nested data frames into a single non-nested data frame |
`x` |	the object to be encoded |
`dataframe` | how to encode `data.frame` objects: must be one of 'rows', 'columns' or 'values' |
`matrix` | how to encode matrices and higher dimensional arrays: must be one of 'rowmajor' or 'columnmajor' |
`Date` | how to encode Date objects: must be one of 'ISO8601' or 'epoch' |
`POSIXt` | how to encode POSIXt (datetime) objects: must be one of 'string', 'ISO8601', 'epoch' or 'mongo' |
`factor` | how to encode factor objects: must be one of 'string' or 'integer' |
`complex` | how to encode complex numbers: must be one of 'string' or 'list' |
`raw`	| how to encode raw objects: must be one of 'base64', 'hex' or 'mongo' |
`null` | how to encode NULL values within a list: must be one of 'null' or 'list' |
`na` | how to print NA values: must be one of 'null' or 'string'. Defaults are class specific |
`auto_unbox` | automatically unbox all atomic vectors of length 1. It is usually safer to avoid this and instead use the unbox function to unbox individual elements. An exception is that objects of class `AsIs` (i.e. wrapped in `I()`) are not automatically unboxed. This is a way to mark single values as length-1 arrays. |
`digits` | max number of decimal digits to print for numeric values. Use `I()` to specify significant digits. Use `NA` for max precision. |
`pretty` | adds indentation whitespace to JSON output. Can be `TRUE/FALSE` or a number specifying the number of spaces to indent. See `prettify` |
`force` | unclass/skip objects of classes with no defined JSON mapping |

Using the function described above, we will read in complaint data.

```r
# example 7: read in a JSON file of consumer complaints data
cc_json <- jsonlite::fromJSON("data/consumer_complaint.json", simplifyDataFrame = TRUE)

# view the structure of the read in data object
str(cc_json)
``` 
 
##### Exporting Data  
To export a JSON file, we can use the `jsonlite::toJSON()` function. To investigate the parameters this function takes, type `?jsonlite::toJSON()` into the console. You should see a bunch of helpful information in the **Viewer Console**. The arguments listed for importing JSON data can also be passed to this function.   

We will now write the JSON file we read in to disc using the following code.
  
```r
# write data from example 7 to disc
write(jsonlite::toJSON(cc_json), "data/consumer_complaint_out.json")
```
  


#### R Data File Formats  
##### Importing Data  
Sometimes we may want to import data from a `.rds` file. These files are R objects. The parameters that can be passed when reading in data using `read_RDS()` include:  

Argument |                     Definition                      |
-------- | --------------------------------------------------- |
`object` | *R object* to serialize. |
`file` | a connection or the name of the file where the *R object* is saved to or read from. |
`ascii` | *a logical*. If `TRUE` or `NA`, an `ASCII` representation is written; otherwise (default), a binary one is used. See the comments in the help for save. |
`version` |	the workspace format version to use. `NULL` specifies the current default version (3). |
`compress` | *a logical* specifying whether saving to a named file is to use "gzip" compression, or one of "gzip", "bzip2" or "xz" to indicate the type of compression to be used. Ignored if file is a connection. |
`refhook` |	*a hook function* for handling reference objects. |  

Using the function described above, we will read in air passenger data.

```r
# example 8: read in a R dataset file
AirPassengers_rds <- readRDS("data/AirPassengers.rds")

# view the structure of the read in data object
str(AirPassengers_rds)
```  

##### Exporting Data  
To export data to an RData set, we can use the `writeRDS()` function. To investigate the parameters this function takes, type `?writeRDS()` into the console. You should see a bunch of helpful information in the **Viewer Console**. The arguments listed for `readRDS()` can also be passed to this function.  

We will now write the air passengers data file we read in to disc using the following code.
  
```r
# write data from example 8 to disc
saveRDS(AirPassengers_rds, "data/AirPassengers_out.rds")
```
  

***  
### Database Connections  
  * [Setting Up A DSN](#setting-up-a-dsn)  
  * [Establishing a Database Connection](#establishing-a-database-connection)  

#### Setting Up A DSN  
  **Resource:** [R-bloggers article](https://www.r-bloggers.com/connecting-r-to-an-oracle-database/) 
Connecting to an Oracle database using R requires that you have set-up a data source name (or DSN). A DSN is a an alias that provides the necessary information and connection details R needs to connect to a specific data database.  

To ensure everything is set-up correctly, please complete the following instructions (outside of RStudio):   
  1. Go to _Start_ and search for and open _Data Sources (ODBC)_ (left picture in image). If you have opened the correct application you should see the screen shown in the right picture in the image below:  
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step1.png)  
  
  2. Once the application is open, click _Add_ under the _User DSN_ tab. You should then be prompted to select a driver. As shown in the image below (Left), select the driver called _Oracle in OraClient 12Home1_ and click _Finish_. After clicking _Finish_ the screen shown below should pop-up (Right), please add the following information into that screen:  
      - **Data Source Name:** CLTST 
      - **TNS Service Name:** cltst. _Note, that even though a drop-down window is provided for the _TNS Service Name_ you may need to type in that window directly _cltst__  
      - **User ID:** Your CHCO ID 
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step2.png)  

 3. Once all of the information has been entered you should test the connection. If Your connection was added correctly, you should see the new _CLTST_ DNS you just added under the _User DSN_ list (as shown in Figure below).  
![](https://github.com/accomer/CHCO-R-training/blob/master/images/DB_conn_step3.png)  

#### Establishing a Database Connection  
RStudio has features which make it easy to connect to a database. This section will focus on how to set-up a database connection, within an RStudio Project. While this connection will remain accessible within the project, it will require re-establishment every time a new project is built. To establish the connection we will rely on the `DBI` and `odbc` R packages. Please follow these steps to set-up your connection:  

  1. Navigate to the environment component in RStudio and click on the button to create a new connection. This will open a window and will list all of the possible connections you can make. In this list, you should see the name of the DSN that you created above. In the Figure shown below, my connection is called "CLTST".
 
![](https://github.com/accomer/CHCO-R-training/blob/master/images/rstudio_db_conn_1.png)  

  2. When you select the DSN that you just created a window will open as shown below. Enter the following code into this window.  

```r
library(DBI)
library(odbc)

con <- DBI::dbConnect(odbc::odbc(),
                 dsn="CLTST",
                 UID = rstudioapi::askForPassword("Database username"),
                 PWD = rstudioapi::askForPassword("Database password"))
``` 
  
Then, change the drop-down window to **Connect from: R Console** and then click "Test". If everything worked correctly, you will see the pop-up window shown in the image to the right in the Figure below. Finally, click "OK". The window should close and two pop-up windows should appear (asking for your username and then password).  

![](https://github.com/accomer/CHCO-R-training/blob/master/images/rstudio_db_conn_2.png)  

  3. As shown in the Figure below, the connection should have been established (after a brief pause). If everything worked correctly your screen should match the Figure shown below. Each time you wish to connect to the database all you need to do is click on the arrow next to the name of the connection, followed by clicking on the **Connect** drop-down menu and selecting the "R Console" option.

![](https://github.com/accomer/CHCO-R-training/blob/master/images/rstudio_db_conn_3.png) 

  4. Finally, let's test our connection by creating a `data.frame` of tables in the Clarity schema. Use the following code to do this:  

```r
# show all tables in the CLARITY schema
Tables = as.data.frame(odbc::dbListTables(con, schema = "CLARITY"))
```

***  
**BREAK:** Please take a 15 minute break to stretch your legs and use the restroom. When we come back we will be jumping right into coding! 😄 👍 👩‍💻 👨‍💻   
***  
  
### Practice  
Before diving back into swirl, I'd like everyone to focus on establishing a connection to the **Clarity Test Database (CLTST)**, as described in the [Database Connections](#database-connections) section above. 

Yesterday, you were asked to complete several sub-lessons from the **"R Programming Alt"** lesson. If you were unable to finish that material, please do that before beginning the material for today's training.  

Today, you will access the **"R Programming Alt"** and **Getting and Cleaning Data** lessons. To do that, please enter the lines of code shown below and follow the prompt. Remember to document your progress in your `swirl_training.nb.html` R Notebook.  

```R
# start swirl
library(swirl)
swirl() 
```   
Complete the following sub-lessons from the **"R Programming Alt"** lesson:  
  - [ ] Looking at Data   
  - [ ] Missing Values  
  - [ ] lapply and sapply   
  - [ ] vapply and tapply    
  - [ ] Functions      

Please note that after you finish each sub-lesson you might be asked:  
  * "Would you like to receive credit for completing this course on Coursera.org?". Please select "No" as you are not signed up for Coursera credit. If you are interested in obtaining this credit at a later date, more information can be found [here](https://www.coursera.org/courses?languages=en&query=r+programming&userQuery=r+programming).  
 * "Would you like to inform someone about your successful completion of this lesson?". Please select "No".   

***  
### Review  
Congratulations! 🎉 You have completed the second day of the training. From today's training you should have a good understanding of the following:  
  1. How to import different kinds of data into R  
  2. How to export data created in R to your working space directory 
  3. How to set-up a database connection and query it

***  
### Homework  
It is strongly recommended that the swirl lessons listed above be completed before starting Day 3 of training.
