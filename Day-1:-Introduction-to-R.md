## CHCO R Training - DAY 1
***  
Today's training will provide an overview of R and RStudio. No prior knowledge of R is required. To make the training more fun for participants, it has been designed to contain a mix of instructor-led lecture and hands-on coding.  

### Installing R and RStudio  
Developers at Statistical Tools for High-Throughput Data Analysis have put together an informative guide for installing R and RStudio on Windows, Mac OSX, and Linux. If anyone is stuck or has not yet installed R or RStudio, please go [here](http://www.sthda.com/english/wiki/installing-r-and-rstudio-easy-r-programming). 

***  

### Schedule  
**9:00-9:15am:** Training Overview  
**9:15-9:30am:** [Environment Set-Up](#installing-r-and-rstudio), [Resource Review](https://github.com/accomer/CHCO-R-training/wiki/Resources), and [Getting Help](https://github.com/accomer/CHCO-R-training/wiki/Help)  
**9:30-10:30am:** [Introduction to R Lecture](#introduction)  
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
  * [Brief History](#brief-history)
  * [The R Environment](#the-r-environment)  
  * [How R Works](#how-r-works)  

### Brief History  
"R is an integrated suite of software facilities for data manipulation, simulation, calculation
and graphical display. It handles and analyzes data very effectively and it contains a suite of
operators for calculations on arrays and matrices. In addition, it has the graphical capabilities
for very sophisticated graphs and data displays. Finally, it is an elegant, object-oriented
programming language".<sup>1</sup>  

The R project was started in 1995 by Robert Gentleman and Ross Ihaka at the University of Auckland. R is an open-source implementation of the S programming language, which was developed by Bell labs in the 70s.<sup>1</sup> Since its development, the popularity of R has continued to grow, quickly becoming one of the most popular languages for Data Science. As shown in [Figure](http://revolution-computing.typepad.com/.a/6a010534b1db25970b01b8d2b9c777970c-800wi) below, a 2017 industry-wide survey conducted by kaggle<sup>2</sup> found that R was the second most commonly utilized language (59.2% of respondents).  

![Figure 1](http://revolution-computing.typepad.com/.a/6a010534b1db25970b01b8d2b9c777970c-800wi)  

Similarly, a recent poll by Stack Overflow staff found that of all of the languages that are post about, R is the least disliked.<sup>3</sup> The author's determined this by measuring the number of tags user's categorized as "liked" or "disliked". Among the least-disliked languages are R, Rust, and Typescript, which are the also the fastest growing languages (see [Figure](https://zgab33vy595fw5zq-zippykid.netdna-ssl.com/wp-content/uploads/2017/10/languages-1-900x675.png) below).  

![Figure 2](https://zgab33vy595fw5zq-zippykid.netdna-ssl.com/wp-content/uploads/2017/10/languages-1-900x675.png)  

Given this popularity, I hope that you are excited that you will be learning more about it. The first part of this training will focus on familiarizing you with the language and how to interact with it via RStudio. It will also provide you with some low-level details on how code is processed, something that is important to know when you plan to use R to analyze big data.  

### The R Environment  
While we don't need an Integrative Development Environment (IDE), like RStudio, to use R there are a lot of reasons why we should use one. Below, I have shown a screenshot of RStudio and have listed some important features.  
  
![Figure 3](https://github.com/accomer/CHCO-R-training/blob/master/images/RStudio_1.png)

  * **What is an IDE?**  
    - An application that that provides a comprehensive suite of features that make programming and software development easier.  
  * **What are the components of an IDE?**  
    - As shown in the figure above, the RStudio IDE consists of four different components:    
      1. **_Source Editor_:** This component is where the scripts are created and contain written code. When using R, you can create an R script, R Notebook, or an R Markdown file. Later, we will talk about how this component is used to open or create new files.  
      2. **_Environment_:** This component contains information about the workspace (i.e. variables and data structures that were created during the current session).  
      3. **_Console_:** Where you can run a single or multiple lines of code. Next to the console you have a _Terminal_ tab. This terminal can be used as expected. There are several nice shortcuts that are built to make it easier to work with the console:  
         + **Ctrl+1** — Move focus to the Source Editor  
         + **Ctrl+2** — Move focus to the Console  
         + **Ctrl+L** — Clear the Console  
         + **Esc** — Interrupt  
      4. **_Help/Plot/Files/Packages_:** This component contains functionality that is important for installing packages, viewing plots, and obtaining documentation on functions from different libraries.

Shortcuts for the Console and Source components can be found [here](https://support.rstudio.com/hc/en-us/articles/200711853).  

Below, I have included a link to a short video which provides a brief overview of the features of RStudio. Let's take a brief pause to watch it before moving on.  

<p><a href="https://vimeo.com/97166163"><img src="https://i.ytimg.com/vi/n3uue28FD0w/hqdefault.jpg?sqp=-oaymwEZCNACELwBSFXyq4qpAwsIARUAAIhCGAFwAQ==&rs=AOn4CLB4Kgd1MjG4_jp1ykstJBumtAZJOQ" width="400" height="225" style="width: 400px; height: 225px;"></a></p><p><a href="https://www.rstudio.com/products/RStudio/">RStudio</a></p>  

Hopefully, the video gave you a good idea of why we want to use an IDE like RStudio when interacting with R.

### How R Works  
R is an interpreted language, not a compiled programming language. This means that lines of codes are interpreted without needing to be compiled (e.g. C, Java or GO). R uses a simple scripting syntax which makes it easy to write programs. Before diving right into the coding, there are a few more general topics that are important to discuss:  
  * [Setting up an R Project](#setting-up-an-r-project)  
  * [Scripts and Notebooks](#scripts-and-notebooks)  
  * [Executing Code](#executing-code)  
  * [Installing Packages and Loading Libraries](#installing-packages-and-loading-libraries), and  
  * [Accessing Function Documentation](#accessing-function-documentation)  

Each of these topics will be reviewed below.  

#### Setting up an R Project  
An [R Project](https://support.rstudio.com/hc/en-us/articles/200526207-Using-Projects) is a way to organize and store information related to an analysis. More often than not, a single R Project is associated with a directory that contains all of the scripts, data, and other documents that are needed to complete an analysis. 

A new project is created by opening R studio and selecting **File** then **Create Project**, from the file menu. When following these instructions, the window shown below will appear. See [Figure](http://www.rstudio.com/images/docs/projects_new.png) below.  

![Figure 4](http://www.rstudio.com/images/docs/projects_new.png)  

From this window the user can either create a new project in a _New Directory_ or create a new project in an _Existing Directory_. Also shown, there is an option for _Version Control_, this is important and will be discussed further on [Day 3](https://github.com/accomer/CHCO-R-training/wiki/Day-3%3A-Data-Manipulation). Once a new project is created a window, with the four components discussed under the [The R Environment](#the-r-environment) section will appear. Although there is no rule about how to best organize an analysis, I prefer to create a single project for each analysis as this provides me with a clean and easy way to keep all of the information organized. We will discuss this idea more in depth during [Day 2](https://github.com/accomer/CHCO-R-training/wiki/Day-3%3A-Data-Wrangling) of training.

#### Scripts and Notebooks  
Once we have created a project, we then need to create scripts. In RStudio, you have a few options for how to do this. If creating an R Package or if wanting to source multiple scripts to a main file, I would recommending using an R script. If you are creating a single standalone script (e.g. a primary script or main file or just a single script), I would recommend using an [R Notebook](https://bookdown.org/yihui/rmarkdown/notebook.html) (which is an R Markdown file with code chunks that can be independently executed). As shown in the [Figure](https://d33wubrfki0l68.cloudfront.net/6c8488fd88918d3c1ccac03cb22b66c4cb011809/a9f2f/lesson-images/code-1-options.png) below, an R Notebook looks an awful lot like a [Jupyter Notebook](http://jupyter.org/).  

![Figure 5](https://d33wubrfki0l68.cloudfront.net/6c8488fd88918d3c1ccac03cb22b66c4cb011809/a9f2f/lesson-images/code-1-options.png)  

R Notebooks are an example of Literate Programming.<sup>4</sup> That means that R Notebooks includes written natural language that is intermixed with chunks of source code and output. This is an important feature that increases the reproducibility of the code and program contained within the Notebook. As shown in the Figure above, the Notebook consists of Markdown fields and code chunks. A Markdown field is where most people write text that does not include code (like the document that are you viewing here). For a more detailed description of this resource, please see the video below.  

<p><a href="https://www.rstudio.com/resources/videos/r-notebook-workflows/?wvideo=9myl7gcv4a"><img src="https://embedwistia-a.akamaihd.net/deliveries/3fce659629b270c21b400f7a932b42dc49fb49f6.jpg?image_play_button_size=2x&amp;image_crop_resized=960x540&amp;image_play_button=1&amp;image_play_button_color=71aadbe0" width="400" height="225" style="width: 400px; height: 225px;"></a></p><p><a href="https://www.rstudio.com/resources/videos/r-notebook-workflows/?wvideo=9myl7gcv4a">R Notebook Workflows – RStudio</a></p>

#### Executing Code  
Now that you have an idea where and what to write your R code in you now need to learn how to execute the code that you have written. In R, you have many options for how to run a line of code. Let's walk through the example snippet of code that I have provided below to provide some context into the very basics.  

```R
x <- rnorm(100)
y <- 2*x + rnorm(100)

```

This snippet is useful because it illustrates the two different types of assignment operators that you can use. The first **"<-"**, is the preferred operator to use in R when you want to assign an evaluated value to a variable. So, in the example above, we can see that we are using **"<-"** as a means to evaluate the expression **rnorm(100)** and assign it to the symbol or variable **"x"**. 

Now, to actually run these lines of codes. If using an R Notebook you have the choice to run a single line, groups of lines, or even a full chunk. To run a single line, you can put your cursor on the line and then use the keyboard shortcut `Ctrl` + `Return`. To run a single line or a group of lines you can highlight the code you want to run and then use the same shortcut, `Ctrl` + `Return`. Alternatively, to run an entire chunk of code, you can either highlight and follow the steps described above or you can click on the green arrow in the upper right corner of the chunk.  

You will have plenty of opportunities to practice writing and running code on your own, but for now it's good to have some initial exposure to some of the more important features.

#### Installing Packages and Loading Libraries  
One of the most frequent tasks you will perform is installing packages and loading of libraries. R libraries provide you with tools (in the form of functions) that can help you to complete your work. Packages are built and maintained by the community; currently there are 12,716 packages. To see a list of currently available R packages by publication date, please go [here](https://cran.r-project.org/web/packages/available_packages_by_date.html). 

To access the functionality of a specific package, you must first install it and then load the library. A package only needs to be installed once, but the library will need to be loaded every time time a new session is started. 

Example code on how to install an R package and load a R Library is shown below.  

```R
# install the ggplot2 package
install.packages("ggplot2")

# load installed library
library(ggplot2)
```

Packages can also be installed (and libraries loaded) using a point-and-click method from RStudio directly. To do that, look for the **Packages** tab in the **Help/Plots/Files/Packages** component or window. From here, click the **Install** button, enter the name(s) of the packages you wish to install and press **OK**. Once the package has been installed, scroll through the list of packages in this window and click the checkbox next to the name of the package that you wish to load. Screenshots describing this process are provided below.  

![](https://github.com/accomer/CHCO-R-training/blob/master/images/package_install.png) 

It is possible to install and load multiple packages at once. For more information, please see this [GitHub Gist](https://gist.github.com/callahantiff/ed3f249d7f4179670f82a174bd810abd).

#### Accessing Function Documentation  
Once a package has been installed, you may be curious as to how you can obtain information on library and it's functions. The first way is to find the package in the list of installed packages in your **Help/Plots/Files/Packages** component. Once here, you will see a description file and links for each function's help page, in alphabetical order. See screenshot below.  

Another method is to use the **Console** and to ask R to provide you with information. This is best suited for situations when you have a question on a specific function. A code snippet and example are provided below.  

```R
?plot
```
When typing this into the console, you will get the following returned to the **Help/Plots/Files/Packages** component.  

![](https://github.com/accomer/CHCO-R-training/blob/master/images/R_doumentation.png) 

Finally, you can also search for packages or functions directly using the [R Documentation](http://www.rdocumentation.org/) website.

***  
**BREAK:** Please take a 15 minute break to stretch your legs and use the restroom. When we come back we will be jumping right into coding! 😄 👍 👩‍💻 👨‍💻   
***  
  
## Practice  
Now that you have been exposed to R and RStudio, it's time to start coding! To make this process more fun, I am going to have you use [`swirl`](https://swirlstats.com/). swirl is an interactive framework that teaches you how to code in R by actually coding in R! Before we can get started I need you to do a few things.

Please follow the steps that are described below.  
  1. Please create a new directory (in whatever location you prefer) for this training and call it **"CHCO_R_Training"**.  
  2. Then, open RStudio and create a new Project within this directory.  
  3. Once you have created this Project, please open a new R Notebook file and save it as **"swirl_training"**. Please take a few minutes to customize your R Notebook to you.  
  4. Open a browser and arrange your desktop so that you can see both the browser window and RStudio.  
  5. Access the code via this [Github Gist](https://gist.github.com/callahantiff/570ec1d8bba1468f2bc98f3d9992c995) and paste it into your Notebook.   
  6. Once everything has been run you are ready to start the `swirl` training. We will begin by accessing the **"R Programming Alt"** lesson. To do that, please enter the lines of code shown below and follow the prompt. 

```r
# start swirl
library(swirl)
swirl() 
```

NOTE. If you are having trouble installing the full set of `swirl()` classes, it is recommend that you instead install each of the course individually. The code for how to do this is shown below.  

```R
# install an individual course
install_from_swirl("R Programming Alt")
install_from_swirl("Data Analysis")
install_from_swirl("Exploratory Data Analysis")
install_from_swirl("Mathematical Biostatistics Boot Camp")
install_from_swirl("Getting and Cleaning Data")
install_from_swirl("Regression Models")
```   

After you have selected the **"R Programming Alt"** lesson, you will see 12 different selections. Today, we will focus on completing the following lessons in this order:  
  - [ ] Basic Building Blocks  
  - [ ] Sequence of Numbers  
  - [ ] Logic  
  - [ ] Vectors (*currently contains an error*)   
  - [ ] Subsetting Vectors  
  - [ ] Matrices and Data Frames (*currently contains an error*)     

Please note that after you finish each sub-lesson you might be asked:  
  * "Would you like to receive credit for completing this course on Coursera.org?". Please select "No" as you are not signed up for Coursera credit. If you are interested in obtaining this credit at a later date, more information can be found [here](https://www.coursera.org/courses?languages=en&query=r+programming&userQuery=r+programming).  
 * "Would you like to inform someone about your successful completion of this lesson?". Please select "No".    

***  
## Review  
Congratulations! 🎉 You have completed the first day of the R training. From today's training you should have a good understanding of the following:  
  1. Who developed R and what it is and can be used for  
  2. What RStudio is and why it's a a resource worth using 
  3. What an R Notebook is, it's different components, and how to create one

***  
### Homework  
It is strongly recommended that the swirl lessons listed above be completed before starting Day 2 of training.

***  
#### References  
  1. Owen WJ (2010). [The R Guide](https://cran.r-project.org/doc/contrib/Owen-TheRGuide.pdf) 
  2. Kaggle (2017). [2017 The State of Data Science & Machine Learning](https://www.kaggle.com/surveys/2017) 
  3. Robinson D (2017). [What are the Most Disliked Programming Languages?](https://stackoverflow.blog/2017/10/31/disliked-programming-languages/)  
  4. Xie Y, Allaire JJ, Grolemund (2018). [R Markdown](https://bookdown.org/yihui/rmarkdown/)