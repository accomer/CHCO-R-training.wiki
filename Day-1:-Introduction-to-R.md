## CHCO R Training - DAY 1
***  

## Schedule  
**9:00-9:15am:** Introductions + Training Overview  
**9:15-9:30am:** [Environment Set-Up](#installing-r-and-rstudio), [Resource Review](https://github.com/accomer/CHCO-R-training/wiki/Resources), and [Getting Help](https://github.com/accomer/CHCO-R-training/wiki/Help)  
**9:30-10:30am:** [Introduction to R Lecture](#introduction)  
**10:30-10:45am:** Break  
**10:45am-11:45am:** [Hands-on Coding Session](#practice)  
**11:45am-12:00pm:** [Review, Homework (optional), and Closing](#review)  

***  
## Installing R and RStudio  
Developers at Statistical tools for high-throughput data analysis (STHDA) have put together a really informative guide to installing R and RStudio on Windows, Mac OSX, and Linux. If anyone is stuck or has not yet installed R or RStudio, please go [here](http://www.sthda.com/english/wiki/installing-r-and-rstudio-easy-r-programming). 

## Training Material  
  * [Introduction](#introduction)  
  * [Practice](#practice)  
  * [Review](#review)  
  * [Homework](#homework)  
  
## Introduction  

### Table of Contents:  
  * [Brief History](#brief-history)
  * [The R Environment](#the-r-environment)  
  * [How R Works](#how-r-works)  

#### Brief History  
"R is an integrated suite of software facilities for data manipulation, simulation, calculation
and graphical display. It handles and analyzes data very effectively and it contains a suite of
operators for calculations on arrays and matrices. In addition, it has the graphical capabilities
for very sophisticated graphs and data displays. Finally, it is an elegant, object-oriented
programming language".<sup>1</sup>  

The R project was started in 1995 by Robert Gentleman and Ross Ihaka at the University of Auckland. R is an open-source implementation of the S programming language, which was developed by Bell labs in the 70s.<sup>1</sup> Since its development, the popularity of R has continued to grow, quickly becoming one of the most popular languages for Data Science. A 2017 industry-wide survey conducted by kaggle<sup>2</sup> found that R was the second most commonly utilized language (59.2% of respondents).  

![](http://revolution-computing.typepad.com/.a/6a010534b1db25970b01b8d2b9c777970c-800wi)  

Similarly, a recent poll by Stack Overflow staff found that of all of the languages that are post about R is the least disliked.<sup>3</sup> The author's determined this by measuring the number of tags user's categorized as "liked" or "disliked". Among the least-disliked languages are R, Rust, and Typescript, which are the also the fastest growing.  

![](https://zgab33vy595fw5zq-zippykid.netdna-ssl.com/wp-content/uploads/2017/10/languages-1-900x675.png)  

Given this popularity, I hope that you are excited that you will be learning more about it. The first part of this training will focus on familiarizing you with the language and how to interact with it via RStudio. It will also provide you with some low-level details on how code is processed, something that is important to know when you plan to use R to analyze big data.  

#### The R Environment  
While we don't need an Integrative Development Environment (IDE), like RStudio, to use R there are a lot of reasons why we might want to use one. Below, I have shown a screenshot of RStudio and have listed some important features.  
  
![](https://github.com/accomer/CHCO-R-training/blob/master/images/RStudio_1.png)

  * **What is an IDE?**  
    - An application that that provides a comprehensive suite of features that make programming and software development easier.  
  * **What are the components of an IDE?**  
    - As shown in the figure above, the RStudio IDE consists of four different components:    
      1. **_Source Editor_:** This component is where the scripts are created and contain written code. When using R, you can create an R script, R Notebook, or an R Markdown file. Later, we will talk about how this component is used to open or create new files.  
      2. **_Environment_:** This component contains information about the workspace (i.e. variables and data structures that were created during the current session).  
      3. **_Console_:** Console is where you can run a single or multiple lines of code. Next to the console you have a _Terminal_ tab. This terminal can be used as expected. There are several nice shortcuts that are built to make it easier to work with the console:  
         + **Ctrl+1** — Move focus to the Source Editor  
         + **Ctrl+2** — Move focus to the Console  
         + **Ctrl+L** — Clear the Console  
         + **Esc** — Interrupt  
      4. **_Help/Plot/Files/Packages_:** This component is important and contains functionality that is important for installing packages, viewing plots, and obtaining documentation on functions from different libraries.

Shortcuts for the Console and Source components can be found [here](https://support.rstudio.com/hc/en-us/articles/200711853).  

Below, I have included a link to a short video which provides a brief overview of the features of RStudio. Let's take a brief pause to watch it before moving on. Hopefully, the video gave you a good idea of why we want to use an IDE like RStudio when interacting with R.  

[![Everything Is AWESOME](https://i.ytimg.com/vi/n3uue28FD0w/hqdefault.jpg?sqp=-oaymwEZCNACELwBSFXyq4qpAwsIARUAAIhCGAFwAQ==&rs=AOn4CLB4Kgd1MjG4_jp1ykstJBumtAZJOQ)](https://vimeo.com/97166163 "RStudio")  

#### How R Works  
R is an interpreted language, not a compiled programming language. This means that lines of codes executed as commands are interpreted without needing to be compiled (e.g. C, Java or GO). R uses a simple scripting syntax . 
-show how to open a new script
-show how to run a line of code
-how to install a new library
-show how to get help on a function



***  
**BREAK:** Please take a 15 minute break to stretch your legs and use the restroom. When we come back we will be jumping right into coding! 😄 👍 👩‍💻 👨‍💻   
***  
  
### Practice  
Introduce swirl and ask that everyone downloads the gist file that will tell them about packrat and help them install swirl dependencies
-in gist file put packrat and here you can remind about aliasing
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
  1. Owen WJ (2010). [The R Guide](https://cran.r-project.org/doc/contrib/Owen-TheRGuide.pdf) 
  2. Kaggle (2017). [2017 The State of Data Science & Machine Learning](https://www.kaggle.com/surveys/2017) 
  3. Robinson D (2017). [What are the Most Disliked Programming Languages?](https://stackoverflow.blog/2017/10/31/disliked-programming-languages/)