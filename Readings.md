Below are all course readings, videos and other recommended resources, as a single list. Those are sent, with comments, through weekly course emails. I did not find the time to write a short reading list, so I wrote a 22-page one.

__Introductions to the material (read those first) →__ [Handbooks](#handbooks) · [Videos](#videos) · [Optional](#optional)

__Jump to a session:__  
[1 (Software)](#1-software) · [2 (Workflow)](#2-workflow) · [3 (Data)](#3-data) · [4 (Visualization)](#4-visualization) · [5 (Description)](#5-description) · [6 (Association)](#6-association)  
[7 (Correlation)](#7-correlation) · [8 (Regression)](#8-regression) · [9 (Nonlinearity)](#9-nonlinearity) · [10 (Surveys)](#10-surveys) · [11 (Classification)](#11-classification) · [12 (Extensions)](#12-extensions)  
(You can also use the sidebar on the right to reach specific sections.)

__Special bonus sections:__  
[Help with R](#bonus-help-with-r) · [R stuff in French](#bonus-r-stuff-in-french) · [SQL](#bonus-sql) · [Web scraping](#bonus-web-scraping) · [Learning more R](#bonus-learning-more-r) · [Keeping up with R](#bonus-keeping-up-with-r) · [Varia](#bonus-various-things)

__Note on availability:__ almost all resources below are free to read online, in one form or another. In a few exceptional cases, I will supply the readings on Google Drive.

## Handbooks

Early in the course, we rely on R-focused handbooks, all of which are readable online, and on a single, short introductory statistics textbook:

- Gerring and Christenson, _[Applied Social Science Methodology][assm]_ (Cambridge University Press, 2017)

  This handbook does not contain any R code, but it provides the simplest and most concise introduction to all statistical topics up to linear regression. Assigned to Sessions 5, 6, 7 and 8.

- Irizarry, _[Introduction to Data Science][irizarry]_ (CRC Press, 2022)

  This handbook is our ‘primary’ R handbook in the first course sessions. The book has been split into two online books, _Introduction to Data Science_ and _Advanced Data Science_, which we will both use. Assigned to Sessions 1, 2, 3, 4 and 5. First edition also [available in Spanish](https://rafalab.dfci.harvard.edu/dslibro/).

- Ismay and Kim, _[Statistical Inference via Data Science. A Modern Dive into R and the tidyverse][moderndive]_ (CRC Press, 2023)

  This handbook is our ‘secondary’ R handbook in the first course sessions. Assigned to Sessions 1, 2, 3, 4 and 5 (both as compulsory and optional).

- Healy, _[Data Visualization. A Practical Introduction][socviz]_ (Princeton University Press, 2019)

  This handbook covers various aspects of plotting things with R and the {ggplot2} package. Assigned to Sessions 4, 8 and 12.

- Wickham _et al._, _[R for Data Science][r4ds]_ (2nd ed., O'Reilly, 2023)

  This is the ‘master’ R handbook to use throughout the course whenever needed, as a reference for both the R language and the `{tidyverse}` functions. Assigned to Sessions 3 and 4, but meant to be used in all subsequent sessions too.

[assm]: https://www.cambridge.org/highereducation/books/applied-social-science-methodology/368D78FE1CEE1E11E559CC5427676E04
[irizarry]: https://rafalab.dfci.harvard.edu/dsbook-part-1/
[moderndive]: https://moderndive.com/
[r4ds]: https://r4ds.hadley.nz/
[socviz]: https://socviz.co/

Later in the course, we continue with R handbooks, but also turn to more research-focused ones for their statistical parts:

- Baumer _et al._, _[Modern Data Science with R][mdsr]_ (2nd ed., CRC Press, 2021)

  A handbook that goes a bit deeper than we do, and which I will frequently recommend as an optional, more advanced read. Cited in Sessions 3 (SQL), 11 and 12.

- Hanck _et al._, _[Introduction to Econometrics with R][hanck23]_ (2023)

  With R examples. Cited in Sessions 8 and 9. Also useful for students who are training in econometrics and need chapters on e.g. panel data, instrumental variables and time series (on that latter topic, you should really check Hyndman and Athanasopoulos, _[Forecasting: Principles and Practice](https://otexts.com/fpp3/)_, 2021).

- Imai, _[Quantitative Social Science][qss]_ (Princeton University Press, 2018)

  With R examples. Cited in Session 6 and 8.

- Llaudet and Imai, _[Data Analysis for Social Science][llaudet-imai22]_ (Princeton University Press, 2022)

  With R examples. Cited in Session 5.

- Li, _[Using R for Data Analysis in Social Sciences. A Research Project-Oriented Approach][li18]_ (Oxford University Press, 2018)

  With R examples. Cited in Session 9.

- Rodrigues, _[Modern R with the tidyverse][rodrigues]_ (2022)

  R-focused, and a useful complement to the Irizarry handbook. Cited in Sessions 1, 2 and 8.

- Sanchez and Marzban, _[All Models Are Wrong: Concepts of Statistical Learning][sanchez-marzban20]_ (2020)

  Theory-only, and harder than most of our other handbooks, but highly insightful and _very_ clearly illustrated. Cited in Sessions 8, 9 and especially 11, mostly as an optional reading.

[hanck23]: https://www.econometrics-with-r.org/
[li18]: https://academic.oup.com/book/27134
[llaudet-imai22]: https://press.princeton.edu/books/hardcover/9780691199429/data-analysis-for-social-science
[mdsr]: https://mdsr-book.github.io/mdsr2e/
[qss]: https://press.princeton.edu/books/paperback/9780691175461/quantitative-social-science
[rodrigues]: https://modern-rstats.eu/
[sanchez-marzban20]: https://allmodelsarewrong.github.io/

## Videos

All sessions will come with a handful of videos to watch, if that's something that works for you. The main sources that you will encounter are:

- Bail, [SICSS Boot Camp][sicss-boot] and [SICSS 2020][sicss-2020]

  Videos from the Summer Institute in Computational Social Science ([SICSS](https://sicss.io/)). The 'Boot Camp' is a series of introductory videos on R and RStudio (cited in Sessions 1, 2, 3 and 4). The 'SICSS 2020' series is an entire summer school, which is cited in Session 12 for its introduction to text analysis.

[sicss-boot]: https://www.youtube.com/playlist?list=PL9UNgBC7ODr46RSz88DCelUdhkLSpRrfZ
[sicss-2020]: https://www.youtube.com/playlist?list=PL9UNgBC7ODr4M1_4RLr4IYcXbHPUWYMrZ

- Rooduijn _et al._, [Basic and Inferential Statistics][rooduijn-yt]

  An excellent introductory statistics online course, from the University of Amsterdam. Cited in Sessions 5, 6, 7 and 8.

[rooduijn-yt]: https://www.youtube.com/@researchmethodsandstatisti2134/playlists

- Pew Research Center, [Methodological Research][pew-methods]

  This institute has published some very accessible 'Methods 101' videos on specific topics. Cited in Sessions 10, on surveys, and 11, on machine learning.

[pew-methods]: https://www.pewresearch.org/topic/methodological-research/

- Robinson, [Tidy Tuesday R Screencasts](https://www.youtube.com/playlist?list=PL19ev-r1GBwkuyiwnxoHTRC8TTqP8OEi8)

  A series of live R-coded screencasts that show how to perform exploratory data analysis on real-world datasets, with lots of data visualization through the `{ggplot2}` package. Cited in Session 4.

- Silge, [Tidy Tuesday R Screencasts](https://www.youtube.com/@JuliaSilge/videos)

  Another series of screencasts showing how to analyse real-world datasets, with many examples of how to run machine learning algorithms through the `{tidymodels}` package bundle. Cited in Sessions 8, 9, 11 and 12.

- Starmer, [StatQuest](https://www.youtube.com/@statquest/playlists)

  Hundreds (literally) of very understandable videos on [basic statistics][starmer-stats] and machine learning. Cited in Sessions 5, 7, 9 and 11.

[starmer-stats]: https://www.youtube.com/playlist?list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9

- El Khadir, [Visually Explained](https://www.youtube.com/@VisuallyExplained/videos)

  Short explanatory videos that show the logic behind many machine learning techniques. Cited in Sessions 8 and 12.

## Optional

Each session has a list of optional resources that will often go further than what we covered in class.

Some sessions will also recommend using [R cheatsheets](https://github.com/rstudio/cheatsheets), although some students have reported that those can be overwhelming.

Many more helpful resources, in multiple languages, are listed on the [Rzine](https://rzine.fr/publication/) website, and the final session contains bonus sections of where to find more R resources.

---

# 1 (Software)

## Handbooks

The chapters below cover essentially the same topics. Read at least one of them, and explore the contents of all handbooks if you are curious about what is to come.

- Ismay and Kim, ch. 1: [‘Getting started’][moderndive-1]
- Irizarry, ch. 1: [‘Getting started with R and RStudio’][ids-1]
- Irizarry, ch. 2: [‘R basics’][ids-2]
- Rodrigues, ch. 1: [‘Getting to know RStudio’][mrt-1]

[moderndive-1]: https://moderndive.com/1-getting-started.html
[ids-1]: https://rafalab.dfci.harvard.edu/dsbook-part-1/R/getting-started.html
[ids-2]: https://rafalab.dfci.harvard.edu/dsbook-part-1/R/R-basics.html
[mrt-1]: https://modern-rstats.eu/getting-to-know-rstudio.html

## Videos

The videos for this session do not involve any R code.

- Bail: [‘Installing R and RStudio’](https://youtu.be/ulIv0NiVTs4)

  If needed. Also covers RStudio basics.

- Rosling, [‘The best stats you’ve ever seen’](https://youtu.be/hVimVzgtD6w) (TED, 2007)

  An inspirational video that you should definitely watch to understand why some people like me love stats (and plots). The screenshot in the slides is from [another, similar video](https://youtu.be/jbkSRLYSojo) (BBC Four, 2010). You can also check the [Gapminder](https://www.gapminder.org/) website, and the related book, _[Factfulness](https://www.gapminder.org/factfulness-book/)_. Rest in peace, Hans.

- Tierney, [‘Statistics for Journalists’](https://www.njtierney.com/post/2013/11/01/stats-for-journo/) (2013)

  A 30-minute video that covers the absolute basics about ’stats and numbers’ — big and little numbers, surveys (and polls), averages, uncertainty, _p_-values, correlation and causation, rare events, risk, and more. Should be compulsory watching for every student (journalist, policymaker, expert) around the world.

## Bonus: Help with R

I predict that there will be a point where the course material will feel like it does not provide the right answer to your questions on how to use R to do specific things. When you reach that point, do the following:

- Check the course material, again.

  The code provided in each session covers a lot of use cases, and the [readings](https://github.com/briatte/dsr/wiki/readings) also cover a _lot_ of ground. Also note that you can search the entire course by keyword online on GitHub ([example search](https://github.com/search?q=repo%3Abriatte%2Fdsr+AND+%28merge+OR+join+OR+inner_join%29&type=code)).

- If your question is about a specific function or package, check the [R help pages](https://www.r-project.org/help.html).

  The help pages are very technical: they have to cover all function arguments, and might be overwhelming, which is why it might be best in many cases to look for package vignettes. Go, for instance, to the [{tidyverse}](https://www.tidyverse.org/) website, and check the [‘Get started’](https://dplyr.tidyverse.org/articles/dplyr.html) page for the `{dplyr}` package.

- Google searches will often lead you to [Stack Overflow](https://stackoverflow.com/), where many users have asked [R-related questions](https://stackoverflow.com/questions/tagged/r).

  Using the R code from the answers that you will find there might be a double-edged sword, as it might lead you to use more base R syntax than we will do in class, or even use different R packages (after installing them). This can be more overwhelming than helpful, but R is a language, and there are many ways to express yourself in it, so feel free to go that way if it helps you finding solutions to our exercises.

## Bonus: R stuff in French

This course is 100% in English, but its wiki has a page with [stuff in French](https://github.com/briatte/dsr/wiki/Stuff-in-French). The [Rzine](https://rzine.fr/publication/) website also links to resources in other languages, like Spanish.

## Optional

- Briatte, [Going with Python](https://github.com/briatte/dsr/wiki/Going-with-Python) (2023)

  The wiki page where I provide a few pointers on how to learn data science with Python. We will not use Python at all in class, but RStudio can run Python, and it might be useful to some of you to learn some Python later on, especially if you are interested in things like Machine Learning (ML), Natural Language Processing (NLP) or Web scraping. We will come back to that in our last session.

- Huntington-Klein, [Library of Statistical Techniques (LOST)][lost] (c. 2023)

  A website that shows you how to code various things in Python, R and Stata. Useful as a reference guide, and as an introduction to the main topics that we will cover together in this course, namely: [data manipulation][lost-data], [data visualization][lost-viz] and [linear regression][lost-ols] (ordinary least squares), plus a quick look at [logistic regression][lost-logit], [geospatial tools][lost-spatial] and a few more things.

[lost]: https://lost-stats.github.io/
[lost-data]: https://lost-stats.github.io/Data_Manipulation/data_manipulation.html
[lost-viz]: https://lost-stats.github.io/Presentation/Figures/Figures.html
[lost-ols]: https://lost-stats.github.io/Model_Estimation/OLS/OLS.html
[lost-logit]: https://lost-stats.github.io/Model_Estimation/GLS/logit_model.html
[lost-spatial]: https://lost-stats.github.io/Geo-Spatial/Geo-spatial.html

- McCullough and Yalta, [‘Spreadsheets in the Cloud – Not Ready Yet’][mccullough-yalta13] (_Journal of Statistical Software_, 2013)

  This article explains one of the reasons why we are using statistical software for this course, instead of a spreadsheet editor. It's not just that spreadsheets are error-prone, that their workflows are mostly irreproducible, and that they have caused a huge amount of mistakes in the past: it's also that they have a history of being computationally inaccurate. Statistical software is more versatile, but also more numerically reliable, than spreadsheet editors. 

[mccullough-yalta13]: https://doi.org/10.18637/jss.v052.i07

- McNamara, [’Key Attributes of a Modern Statistical Computing Tool’][mcnamara19] (_The American Statistician_, 2019)

  [Free preprint.][mcnamara19-preprint] This article lists the qualities that are gradually being built into statistical software like R. Note the importance of the learning curve for beginners, and the importance of visualization.

[mcnamara19]: https://doi.org/10.1080/00031305.2018.1482784
[mcnamara19-preprint]: https://arxiv.org/abs/1610.00985

# 2 (Workflow)

## Handbooks

- Irizarry, ch. 2: [‘R basics’][ids-2-again] (again)

  This chapter covers basic R syntax, with all its oddities. Treat R as a language: do not expect to learn it in a single week!

[ids-2-again]: https://rafalab.dfci.harvard.edu/dsbook-part-1/R/R-basics.html

- Irizarry, ch. 4: [‘The tidyverse’][ids-4] (up to Section 4.8)

  This chapter introduces the main bundle of packages that we will be using throughout the course.

[ids-4]: https://rafalab.dfci.harvard.edu/dsbook-part-1/R/tidyverse.html

- Irizarry, ch. 5: [‘Importing data’][ids-5]

  This chapter anticipates on our next session. The essential concept that you should take out of it at that stage is that of setting the working directory, which is essential in order for R to find your files (your datasets).

[ids-5]: https://rafalab.dfci.harvard.edu/dsbook-part-1/R/importing-data.html

## Videos

- Bail: [‘R basics’](https://youtu.be/vVcH_OvrLEM)

  A very easy-to-follow introduction to the core mechanics of R. Think of it as the ‘greetings’ lesson that every language course starts with: ‘hello, my name is, I am _x_ years-old, what is your name?’ and so on.

## Cheatsheets

Compulsory:

- [RStudio IDE](https://github.com/rstudio/cheatsheets/raw/main/rstudio-ide.pdf)

  This cheatsheet will show you the many different parts of RStudio. You will not need to use even 10% of the software in class: just focus on setting the working directory, opening scripts, and executing code. Some keyboard shortcuts will be very useful for that: learn them as soon as possible.

- [Base R](https://github.com/rstudio/cheatsheets/raw/main/base-r.pdf)

  This cheatsheet documents the ‘base R’ syntax, which you will need to understand well enough to manipulate R objects like data frames. This course will teach you the basics. Remember to ask for explanations in class if you do not understand the syntax of a function: I need you to tell me when you need help!

Optional:

- [The multiple syntaxes of R](https://github.com/rstudio/cheatsheets/raw/main/syntax.pdf)

  This cheatsheet will show that R actually has three sub-syntaxes: ‘base R’ (with lots of `hard[brackets]` and `$` signs), ‘formula’ syntax (of the `y ~ x1 + x2:x3` form), and ‘tidy’ syntax, with lots of `%>%` pipes. We will use all three syntaxes in class, but will give priority to tidy syntax when possible.

- [Stata to R](https://github.com/rstudio/cheatsheets/raw/main/stata2r.pdf)

  A cheatsheet for Stata users. Obviously recommended only if you are proficient enough in Stata to find this useful. For more advanced users: see also [stata2r.github.io](https://stata2r.github.io/), which explains how to translate Stata into R using the `{data.table}` (for data manipulation) and `{fixest}` (for regression models) packages.

## Optional

- Rodrigues, ch. 2: [‘Objects, their classes and types, and useful R functions to get you started’][mrt-2]

  This chapter covers basic R syntax and some specific data formats, like factors and dates. You will hear again about those data formats during our next session.

[mrt-2]: https://modern-rstats.eu/objects-their-classes-and-types-and-useful-r-functions-to-get-you-started.html

# 3 (Data)

## Handbooks

- Ismay and Kim, ch. 3: [‘Data wrangling’][moderndive-3]

  A simple introduction to the main ‘verbs’ (functions) of the `{dplyr}` package, in very similar fashion to what we did in class.

[moderndive-3]: https://moderndive.com/3-wrangling.html

- Irizarry, ch. 4: [‘The tidyverse’][ids-4] (up to Section 4.8)

  This chapter was already assigned last week -- if you have not yet read it, do so now! It covers the `{tidyverse}` package bundle and shows how to subset (`filter`), aggregate (`group_by`) and summarise (`summarise`) your data, using functions from the `{dplyr}` package.

[ids-4]: https://rafalab.dfci.harvard.edu/dsbook-part-1/R/tidyverse.html
  
- Irizarry, ch. 13: [‘Joining tables’][ids-13]

  Read this chapter to learn everything you need to know about a very common data operation: merging – or ’joining’ – datasets. This will be very helpful, very soon. The chapter also uses the `{dplyr}` package and its 'join' functions, which are inspired by the [SQL](https://en.wikipedia.org/wiki/SQL) language.

[ids-13]: https://rafalab.dfci.harvard.edu/dsbook-part-1/wrangling/joining-tables.html

<!-- - Rodrigues, ch. 3: [‘Reading and writing data’][mrt-3] -->
<!-- [mrt-3]: https://modern-rstats.eu/reading-and-writing-data.html -->

The next handbook readings come from the _[R for Data Science](https://r4ds.hadley.nz/)_ handbook, by some of the authors of the `{tidyverse}` package bundle. I am listing them here primarily for future reference, by which I mean, know that those chapters exist if you need (or rather, when you will need) help later with data management:

- Wickham _et al._, ch. 4: [‘Data transformation’](https://r4ds.hadley.nz/data-transform)
- Wickham _et al._, ch. 8: [‘Data import’](https://r4ds.hadley.nz/data-import)
- Wickham _et al._, ch. 20: [‘Joins’](https://r4ds.hadley.nz/joins) (on joining/merging datasets)

<!-- - Wickham and Grolemund, ch. 10: [‘Tibbles’](https://r4ds.had.co.nz/tibbles.html) (from the 1st edition of the handbook) -->

Furthermore, the following chapters might also be useful, for dealing with specific aspects of data management. All of them come from the [‘Transform’](https://r4ds.hadley.nz/transform) section of the handbook, which has even more to offer:

- Wickham _et al._, ch. 6: [‘Data tidying’](https://r4ds.hadley.nz/data-tidy) (on pivoting/reshaping datasets)
- Wickham _et al._, ch. 15: [‘Strings’](https://r4ds.hadley.nz/strings)
- Wickham _et al._, ch. 17: [‘Factors’](https://r4ds.hadley.nz/factors)
- Wickham _et al._, ch. 18: [‘Dates and times’](https://r4ds.hadley.nz/datetimes)

## Cheatsheets

- [Data import](https://github.com/rstudio/cheatsheets/raw/main/data-import.pdf)

  An overview of how to read common data formats into R. Do not worry too much about this: most of the data that we will use in class will come from CSV and TSV datasets, which are easy to read with the `{readr}` package. We will also use Stata and possibly SPSS datasets, which can be read with the `{haven}` package. Last, we will very occasionally read spatial data formats with the `{sf}` package.

- [Data transformation](https://github.com/rstudio/cheatsheets/raw/main/data-transformation.pdf)

  An overview of ‘tidyverse’ functions to perform data wrangling. Do not feel overwhelmed: you will learn many of those on the fly, as we go. Just remember this cheatsheet exists if you need a quick guide to ‘how to do _x_ to a dataset’ (or more precisely, a ‘data frame’ or a ‘tibble’) in R.

Some cheatsheets will come in handy when you face special data formats, such as:

- [Dates](https://github.com/rstudio/cheatsheets/raw/main/lubridate.pdf)
- [Labelled data](https://github.com/rstudio/cheatsheets/raw/main/labelled.pdf) (used in surveys)

## Videos

- Bail: [‘Data wrangling’](https://youtu.be/sXVP9256JSQ)

  This video will introduce you to some of the functions available via the `{dplyr}` package, which is part of the `{tidyverse}` package bundle. The video is simple enough to reinforce your understanding of R basics, e.g. loading packages.

- Bail: [‘Data visualization’](https://youtu.be/G2lMBNkbggg)

  You might have noticed that I have slipped a few plots in the course material. I usually build those with the `{ggplot2}` package, which comes with its own visualization syntax. This video provides a good example of how to use this package.

  As said in the previous section, visualization will be covered more at length in our next workshop.

- There are a few more videos mentioned towards the end of my slides.

  The total runtime of those videos is too high for you to be able to watch that many of them, but just like for the (many) readings above, you should note that they exist, that they are available for future reference, and that you will still be learning data wrangling by the end of this course.

## Optional

- Briatte, _[Quantitative Social Science Data][briatte-qssd]_ (2023)

  A Web page that lists many social science datasets, in case you need some for other research projects.

[briatte-qssd]: https://f.briatte.org/teaching/quanti/data

- Broman and Woo, [‘Data Organization in Spreadsheets’][broman-woo18] (_The American Statistician_, 2018)

  [Free to read online.][broman-woo18-online] While spreadsheet editors are not suitable for analysing data (see the McCullough and Yalta 2013 reading from Session 1), organising data within spreadsheets is a different topic. This article covers the basics of how to do so in order for the result to be ‘machine-readable’ (i.e. understandable by a computer for import).

[broman-woo18-online]: https://kbroman.org/dataorg/
[broman-woo18]: https:://doi.org/10.1080/00031305.2017.1375989

- Elff, _[Data Management with R][elff20]_ (Sage, 2020)

  A full book on the topic of data wrangling, with many ‘notebooks’ to illustrate how to handle survey, spatial and text data in R. Cited in the slides. I am citing this book for reference: it actually covers _more_ than we need (for now), and you have limited time, so you might prefer sticking to the other readings.

[elff20]: https://www.elff.eu/book/data-management-r/

- Ellis and Leek, [‘How to Share Data for Collaboration’][ellis-leek17] (_PeerJ Preprints_, 2017)

  Free to read online. Like the Broman and Woo 2018 reading above, part of a series of [preprints on data science][peerj-ds], and a useful read if you end up working in e.g. a research team and need to learn about good practices in data sharing.

[ellis-leek17]: https://doi.org/10.7287/peerj.preprints.3139v5
[peerj-ds]: https://peerj.com/collections/50-practicaldatascistats

- Weidmann, _[Data Management for Social Scientists][weidmann23]_ (Cambridge University Press, 2023)

  Free to read online (open access). A book that touches all bases, from using spreadsheets to relational databases, with chapters on special (spatial, text, network) data types. Uses R, of course.

[weidmann23]: https://www.cambridge.org/core/books/data-management-for-social-scientists/33356BF6DE034B25239DCF7C436CBFCD

- Wickham, [‘Tidy Data’][wickham14] (_Journal of Statistical Software_, 2014)

  Free to read online. A paper that explains why it makes sense to strive for ‘tidy’ data, which we will cover in class. (A related argument is that ‘tidy’ data allows for [‘split-apply-combine’][wickham11-doi] operations, but that's less central to our goals right now.)

[wickham14]: https://vita.had.co.nz/papers/tidy-data.html
[wickham14-doi]: https://doi.org/10.18637/jss.v059.i10
[wickham11-doi]: https://doi.org/10.18637/jss.v040.i01

## Bonus: SQL

Special section for those of you who want to understand how to use SQL, within R or on its own.

- Baumer _et al._, ch. 15: [‘Database querying using SQL’][baumer-15]
- Baumer _et al._, ch. 16: [‘Database administration’][baumer-16]

  The two chapters above cover a lot of SQL basics, and how to implement them from within R. The first chapter uses its own SQL source, but the second one explains how to create database connections.

[baumer-15]: https://mdsr-book.github.io/mdsr2e/ch-sql.html
[baumer-16]: https://mdsr-book.github.io/mdsr2e/ch-sql2.html

- Posit/RStudio, [Best Practices in Working with Databases][rstudio-db]

  An absolute must-read if you are going to use databases (DBs) through RStudio, which has been extended with many features with DB users in mind.

[rstudio-db]: https://solutions.posit.co/connections/db/

- Weidmann, _[Data Management for Social Scientists][weidmann23-website]_ (Cambridge University Press, 2023)

  [Free to download from the publisher's website.][weidmann23] Explains how to use SQL, and the PostgreSQL relational database system in particular, from within R. Comes with a useful set of additional chapters on spatial, network and text data.

[weidmann23-website]: https://dmbook.org/
[weidmann23]: https://www.cambridge.org/core/books/data-management-for-social-scientists/33356BF6DE034B25239DCF7C436CBFCD

- Wickham _et al._, ch. 22: [‘Databases’](https://r4ds.hadley.nz/databases)

  From the handbook that you have already started reading a lot from. Introduces the two key packages beyond `{dplyr}` to work with databases in R, the `{DBI}` package, which contains ‘drivers’ to handle database connections, and the `{dbplyr}` package.

## Bonus: Web scraping

If you hear or read about Web scraping during this class and are interested in learning more on how to get data from the Web into R, start with the following:

- Bail: [APIs](https://youtu.be/jde_c7pB5U8)
- Bail: [Web scraping](https://youtu.be/LjTZNmBjC5Q)

  Two short videos that introduce their respective topics very well, in case you just want a very quick overview of what lies ahead.

- Gruber, [Introduction to Web Scraping and Data Management for Social Scientists][gruber24] (2024)

  An excellent two-day workshop that covers every aspect of Wb scraping, including headless browsing.

[gruber24]: https://github.com/JBGruber/ess-v2-web-scraping-data-management

- McCrain, [RSelenium Tutorial][mccrain] (2020)

  An online tutorial on how to use the `{rvest}` package to scrape complex Web pages, where the user needs to click on elements of the Web page to access some of its content. This aspect of Web scraping relies on ‘headless browsing’ (see the description of the resource below).

[mccrain]: https://joshuamccrain.com/tutorials/web_scraping_R_selenium.html

- Pittard, _[Web Scraping with R][pittard22]_ (online book, 2022)

  An online book that covers the essentials, including [working with APIs][pittard22-api]. Very well-illustrated, but fairly limited on [a key topic][pittard22-hb], ‘headless browsing’ with packages like `{RSelenium}`, which is a way to use a Web browser programmatically in order to render JavaScript and get data from complex Web pages (see [this example](https://gist.github.com/yjunechoe/0b828df2cd2a48ccc35d6c0973013872) for a demo, as well as the McCrain tutorial above).

[pittard22]: https://steviep42.github.io/webscraping/book/
[pittard22-api]: https://steviep42.github.io/webscraping/book/APIs.html
[pittard22-hb]: https://steviep42.github.io/webscraping/book/APIs.html#rselenium

# 4 (Visualization)

## Handbooks

- Irizarry, ch. 7: [‘ggplot2’][ids-7]
- Irizarry, ch. 8: [‘Visualizing data distributions’][ids-8]
- Irizarry, ch. 9: [‘Data visualization in practice’][ids-9]
- Irizarry, ch. 10: [‘Data visualization principles’][ids-10]
- Ismay and Kim, ch. 2: [‘Data visualization’][moderndive-2]

[ids-7]: https://rafalab.dfci.harvard.edu/dsbook-part-1/dataviz/ggplot2.html
[ids-8]: https://rafalab.dfci.harvard.edu/dsbook-part-1/dataviz/distributions.html
[ids-9]: https://rafalab.dfci.harvard.edu/dsbook-part-1/dataviz/gapminder.html
[ids-10]: https://rafalab.dfci.harvard.edu/dsbook-part-1/dataviz/dataviz-principles.html
[moderndive-2]: https://moderndive.com/2-viz.html

An alternative to the chapters above is Healy's _[Data Visualization](https://socviz.co/)_ handbook, which goes a bit further into how to use `{ggplot2}` effectively:

- Healy, ch. 3: [‘Make a plot’](https://socviz.co/makeplot.html#makeplot)
- Healy, ch. 4: [‘Show the right numbers’](https://socviz.co/groupfacettx.html#groupfacettx)
- Healy, ch. 5: [‘Graph tables, add labels, make notes’](https://socviz.co/workgeoms.html#workgeoms)

The Healy handbook even has a chapter on maps, which we only touched upon and will come back to at the end of the course:

- Healy, ch. 7: [‘Draw maps’](https://socviz.co/maps.html#maps)

Last, note that there is also an entire [‘Visualize’](https://r4ds.hadley.nz/visualize) section in the Wickham _et al._ handbook:

- Wickham _et al._, ch. 10: [‘Layers’](https://r4ds.hadley.nz/layers)
- Wickham _et al._, ch. 11: [‘Exploratory data analysis’](https://r4ds.hadley.nz/eda)
- Wickham _et al._, ch. 12: [‘Communication’](https://r4ds.hadley.nz/communication)

## Cheatsheets

- [Data transformation](https://github.com/rstudio/cheatsheets/raw/main/data-transformation.pdf) (again)
- [Data visualization](https://github.com/rstudio/cheatsheets/raw/main/data-visualization.pdf)

## Videos

- Bail: [‘Data wrangling’](https://youtu.be/sXVP9256JSQ)

  This video was also already assigned last week. It is still relevant to watch it now if you did not next week, as it covers the basics of data wrangling.

- Bail: [’Data visualization’](https://youtu.be/G2lMBNkbggg)

  This video was also already assigned last week. It shows the same kind of operations that we did interactively ('live') in class.

- Robinson: [‘Analyzing the Kenya census in R’](https://www.youtube.com/playlist?list=PL19ev-r1GBwkuyiwnxoHTRC8TTqP8OEi8)

  A screencast example of how to use `{ggplot2}` to explore a dataset, including through maps.

- Robinson: [‘Analyzing deforestation in R’](https://www.youtube.com/watch?v=dM_0zjj4TtM&list=PL19ev-r1GBwkuyiwnxoHTRC8TTqP8OEi8&index=13&t=634s)

  Another good screencast example of how to explore a survey, including through maps.

## Optional

- Chang, _[R Graphics Cookbook][chang23]_ (O'Reilly, 2nd ed., 2023)

  Free to read online. A very good go-to reference handbook for producing common plots (bar plots, line graphs, etc.) with the `{ggplot2}` package, with dozens of examples.

[chang23]: https://r-graphics.org/

- Emaasit, [`{ggplot2}` extensions](https://exts.ggplot2.tidyverse.org/gallery/) (c. 2023)

  A gallery of `{ggplot2}` extensions, that is, R packages that have been built on top of the package to facilitate various types of plots. See also Erik Gahner Larsen's [awesome `{ggplot2}`](https://github.com/erikgahner/awesome-ggplot2) list for a nice selection of [themes and color palettes](https://github.com/erikgahner/awesome-ggplot2#themes-and-aesthetics) to use with it.

- Heiss, [Data Visualization with R](https://datavizs23.classes.andrewheiss.com/) (2023)

  An entire course that covers the core principles of graphic design, and how to apply them with `{ggplot2}`. I do not usually recommend courses in this section, because there is [a special wiki page](https://github.com/briatte/dsr/wiki/elsewhere) for that, but this course is exceptionally good, with highly informative slides, video-recorded examples, and lots of good code and other resources.

- Holtz, [R Graph Gallery](https://r-graph-gallery.com/) (c. 2023)

  Many different types of plots, all coded in R, mostly with the `{ggplot2}` package. Cited in the slides.

- Munzner, _[Visualization Analysis and Design][munzner14]_ (CRC Press, 2014)

  An excellent book on visualization ‘theory’ -- the fundamentals on how data abstraction works. The website linked to above has an entire online course on the topic, plus many sorter talks, all of which are like the book, extremely clear and well-illustrated. Tangential to the course, but highly recommended.

[munzner14]: https://www.cs.ubc.ca/~tmm/vadbook/

- Tufte, _[The Visual Display of Quantitative Information](https://www.edwardtufte.com/tufte/books_vdqi)_ (2nd ed., Graphics Press, 2001)

  A beautiful treaty on data visualization. ‘VDQI’ is the kind of book that you will make you fall in love with a topic, and that you will keep mentioning over the years on every possible occasion. Tangential to the course, but highly recommended.

- Wickham, [‘A Layered Grammar of Graphics’][wickham10] (_Journal of Computational and Graphical Statistics_, 2010)

  Hadley Wickham is the main author of the `{ggplot2}` package, which implements the ‘grammar of graphics’ logic in R. This article explains what that grammar, which was designed by [Leland Wilkinson](https://en.wikipedia.org/wiki/Leland_Wilkinson), actually is.

[wickham10]: https://vita.had.co.nz/papers/layered-grammar.html

- Wickham _et al._, _[ggplot2: Elegant Graphics for Data Analysis][ggplot2-book]_ (Springer, 3rd ed., 2023)

  Free to read online. The book that explains the complete mechanics of `{ggplot2}`.

[ggplot2-book]: https://ggplot2-book.org/

- Wickham _et al._, [‘Visualizing Statistical Models’][wickham15] (_Statistical Analysis and Data Mining_, 2015)

  [Free preprint.][wickham15-preprint] A paper on how to visualize various kinds of models, and why doing so is crucial. The transition [from tables to graphs][kastellec-leoni07] is still very much an ongoing process in academic research, and R is [helping with that][dotwhisker].

[wickham15]: https://doi.org/10.1002/sam.11271
[wickham15-preprint]: https://vita.had.co.nz/papers/model-vis.html
[kastellec-leoni07]: https://doi.org/10.1017/S1537592707072209
[dotwhisker]: https://fsolt.org/dotwhisker/articles/kl2007_examples.html

- Wilke, _[Fundamentals of Data Visualization][wilke19]_ (O'Reilly, 2019)

  Free to read online. Yet another great book on the principles of data visualization.

[wilke19]: https://clauswilke.com/dataviz/

# 5 (Description)

## Handbooks

The next sessions will feature more handbook readings than the previous ones. Here are a few relevant chapters from the handbooks that we have already used:

- Irizarry, _Advanced Data Science_, ch. 1: [‘Summary statistics’][ads-1]

  This chapter covers summary statistics (mean, median, percentiles etc.) and their relationship to density curves, boxplots, and the normal distribution. The [next chapter][ads-2] also explains methods to identify outliers.

[ads-1]: https://rafalab.dfci.harvard.edu/dsbook-part-2/summaries/distributions.html
[ads-2]: https://rafalab.dfci.harvard.edu/dsbook-part-2/summaries/robust-summaries.html

- Irizarry, _Advanced Data Science_, ch. 5: [‘Random variables’][ads-5]

  This chapter explains how the theoretical properties of random variables and probability distributions can be leveraged to estimate population statistics from samples. The key concept that connects them is the standard error (SE). The chapter covers the Central Limit Theorem (CLT) and the Law of Large Numbers (LLN), which explain why we strive for large sample sizes (large ‘N’) when we collect data.

[ads-5]: https://rafalab.dfci.harvard.edu/dsbook-part-2/prob/random-variables-sampling-models-clt.html

- Irizarry, _Advanced Data Science_, section on [‘Statistical inference’][ids-inf]

  This is a series of chapters that cover estimation (going from ‘sample’ to ’population’), confidence intervals, _p_-values, and much more. Read whatever you need to catch up on the topics mentioned in class.

[ids-inf]: https://rafalab.dfci.harvard.edu/dsbook-part-2/inference/intro-inference.html

- Ismay and Kim, Appendix A: [‘Statistical Background’][moderndive-a]

  This reading is presented as a glossary. It covers basic summary statistics (mean, median, etc.), the normal distribution, and log10 transformations. We use log-transformations at several points in this course, so take a look at that part if you are not familiar with them.

[moderndive-a]: https://moderndive.com/A-appendixA.html

At that stage, I also want to introduce another handbook, Llaudet and Imai's _[Data Analysis for Social Science][llaudet-imai]_, which comes with more details on the statistical side of things, and which also includes lots of R code examples. I recommend reading the following chapters:

- Llaudet and Imai, ch. 3: ‘Inferring population characteristics via survey research’
- Llaudet and Imai, ch. 6: ‘Probability’
- Llaudet and Imai, ch. 7: ‘Quantifying uncertainty’

[llaudet-imai]: https://press.princeton.edu/books/hardcover/9780691199429/data-analysis-for-social-science

(The chapters are on Google Drive.)

## Videos

- Rooduijn _et al._, Basic Statistics Module 4: [‘Probability distributions’][rooduijn-b4]
- Rooduijn _et al._, Basic Statistics Module 5: [‘Sampling distributions’][rooduijn-b5]
- Rooduijn _et al._, Basic Statistics Module 6: [‘Confidence intervals’][rooduijn-b6]

  Use the three modules above to catch up on (or revise) your introductory statistics course -- you know, the one you took as an undergraduate, but which you then quickly forgot almost everything about. I am not recommending [Module 1 on variables, distributions and descriptive statistics][rooduijn-b1], but it might also help if you cannot even remember e.g. what a median is.

[rooduijn-b4]: https://www.youtube.com/playlist?list=PLyLpEs0x9BnlQ9yc8ZJd6KDm2TGxMYbLV
[rooduijn-b5]: https://www.youtube.com/playlist?list=PLyLpEs0x9BnnhqKaehi7X42p-hET5Hu0w
[rooduijn-b6]: https://www.youtube.com/playlist?list=PLyLpEs0x9Bnnq2P2jx8HvvBnUxqzBeXFr
[rooduijn-b1]: https://www.youtube.com/playlist?list=PLyLpEs0x9Bnkdzf7bx1J3hMZwZfBhan0e

- Starmer: [‘Statistics Fundamentals’][starmer-fundamentals]

  Throughout this course, I will mostly recommend watching the Rooduijn _et al._ videos on various topics. However, if those do not work for you for any reason, you might be able to ‘fall back’ on this other source, which covers very similar grounds. Make a note of it, as I will not systematically link to it in the next few weeks.

[starmer-fundamentals]: https://www.youtube.com/playlist?list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9

## Optional

- Gerring and Christenson, ch. 18: ’Univariate statistics’
- Gerring and Christenson, ch. 19: ’Probability distributions’

  (On Google Drive.) A no-code introduction to descriptive statistics and distributions. Recommended if you are looking for something short: each chapter is less than 10 pages, with many graphs.

- Ismay and Kim, ch. 7: [‘Sampling’][moderndive-7]

  A full dive into how sampling works, and what we can derive from it. Ends on an interesting section on polls, which is a bit more developed than what you might have read on that topic in Irizarry's handbook.

[moderndive-7]: https://moderndive.com/7-sampling.html

- Ismay and Kim, ch. 8: [‘Bootstrapping and confidence intervals’][moderndive-8]

  This chapter goes deeper into the core topics of the session. It specifically covers bootstrapping, a method that involves resampling the data in order to produce ‘bootstrapped’ confidence intervals. To see how to use those in association tests, take a look at Appendix B of the book, [‘Inference Examples’][moderndive-b].

[moderndive-8]: https://moderndive.com/8-confidence-intervals.html
[moderndive-b]: https://moderndive.com/B-appendixB.html

# 6 (Association)

## Handbooks

For this week, I want to recommend fewer readings, from two handbooks that I have not recommended so far:

- Gerring and Christenson, ch. 20: ’Statistical inference’
- Gerring and Christenson, ch. 21: ‘Bivariate statistics’ (up to p. 322)

  (On Google Drive.) Read those if you have never studied association tests before, or if you need a refresher on how they work. The chapters are very short, to the point, and well illustrated. Focus on understanding what statistical significance really means.

- Imai, _Quantitative Social Science_, ch. 7: ‘Uncertainty’

  (On Google Drive.) This chapter covers the same theoretical points as those above, and adds a bunch of useful examples with R code.

## Videos

- Blackwell, Data Analysis and Politics, [Video 27: Confidence Intervals][gov51-27]
- Blackwell, Data Analysis and Politics, [Video 29: What Are Hypothesis Tests?][gov51-29]
- Blackwell, Data Analysis and Politics, [Video 30: Tests of a Single Mean][gov51-30]
- Blackwell, Data Analysis and Politics, [Video 31: Two-sample Tests][gov51-31]

[gov51-27]: https://gov51.mattblackwell.org/weeks/10-estimation/#lecture-video-27-confidence-intervals-1
[gov51-29]: https://gov51.mattblackwell.org/weeks/11-hypothesis-tests/#lecture-video-29-what-are-hypothesis-tests-1
[gov51-30]: https://gov51.mattblackwell.org/weeks/11-hypothesis-tests/#lecture-video-30-tests-of-a-single-mean-1
[gov51-31]: https://gov51.mattblackwell.org/weeks/11-hypothesis-tests/#lecture-video-31-two-sample-tests-1

  An alternative to the Roodjuin _et al._ videos listed below. The videos are possibly a bit longer to watch, but are also more focused on the specific aspects of null hypothesis significance testing that you should be concentrating on. The [rest of the course](https://gov51.mattblackwell.org/schedule/) will give you an idea of how Harvard University approaches the same topics that we cover in class.

- Rooduijn _et al._, Basic Statistics Module 7: [‘Significance tests’][rooduijn-b7]
- Rooduijn _et al._, Inferential Statistics Module 1: [‘Comparing two groups’][rooduijn-i1]
- Rooduijn _et al._, Inferential Statistics Module 2: [‘Categorical association’][rooduijn-i2]

  Pretty much everything you need to know about association tests and statistical significance. This is a very broad topic, and the ‘Inferential Statistics’ course has modules that we will not cover at all, e.g. [non-parametric tests][rooduijn-nptests], which are complementary to those that we are looking at in class, and [analysis of variance (ANOVA)][rooduijn-anova], which we will ignore entirely in order to focus on regression models.

[rooduijn-b7]: https://www.youtube.com/playlist?list=PLyLpEs0x9BnkUdochj7JEC-2javLshojj
[rooduijn-i1]: https://www.youtube.com/playlist?list=PLyLpEs0x9Bnl2e68nd7M6lecUqUNu2Sgn
[rooduijn-i2]: https://www.youtube.com/playlist?list=PLyLpEs0x9BnkqWS0k674CckSeAeJ4A3W7
[rooduijn-nptests]: https://www.youtube.com/playlist?list=PLyLpEs0x9Bnmq_FhZ3HymLnTqA2ecHgnh
[rooduijn-anova]: https://www.youtube.com/playlist?list=PLyLpEs0x9BnkO9SHYqGBslnKGt7V8jp6O

## Optional

- Gelman et al. _[Regression and Other Stories](https://avehtari.github.io/ROS-Examples/)_ (Cambridge University Press, 2020), ch. 3 (‘Some basic methods in mathematics and probability’) and 4 (‘Statistical inference’)

  A fuller treatment of the basics: weighted averages, logarithms, probability distributions, standard errors, statistical significance and hypothesis testing. The authors are rightfully hostile to a lot of the language used to describe _p_-values and errors: read the second chapter to understand why (or read this [4-page article on the same topic](https://stat.columbia.edu/~gelman/research/published/pvalues3.pdf)). The rest of the book covers regression modelling in depth, using Bayesian inference: I will recommend it again (as an optional reading) in due time.

- Greenland, [‘Connecting Simple and Precise _p_-values to Complex and Ambiguous Realities’](https://doi.org/10.1111/sjos.12645) (_Scandinavian Journal of Statistics_, 2023)

  The truth about the misuse of _p_-values. Another good treatment of the issue is Imbens, [‘Statistical Significance, 𝑝-Values, and the Reporting of Uncertainty’](https://www.jstor.org/stable/27041219) (_Journal of Economic Perspectives_, 2021). And although you probably do not need an entire book on the matter, [it exists](https://www.jstor.org/stable/10.3998/mpub.186351).

- Ismay and Kim, ch. 9: [‘Hypothesis testing’][moderndive-9]

  This chapter is interesting because it shows how to use the `{infer}` package to perform association tests from bootstrapped statistics (see the optional readings of the previous session for an introduction to those). The chapter also contains a helpful section on [interpreting hypothesis tests](https://moderndive.com/9-hypothesis-testing.html#ht-interpretation).

[moderndive-9]: https://moderndive.com/9-hypothesis-testing.html

- Lindeløv, [Common statistical tests are linear models][lindelov] (2019)

  This link shows you that what we are covering right now in class can in fact be completely subsumed into our later topics: linear (and nonlinear) models. This is why, next week, I will _very_ briefly cover linear correlation, and then skip directly to simple linear regression: because correlation is just the standardized coefficient in a bivariate regression model.

[lindelov]: https://lindeloev.github.io/tests-as-linear/

# 7 (Correlation)

## Handbooks

I am going to assume that you have some late readings to do from the past few weeks (such as passive-aggressive way to tell you to do your homework…), and will therefore only recommend reading a few handbook pages for this session:

[moderndive-5]: https://moderndive.com/5-regression.html

- Gerring and Christenson, ch. 21: ’Bivariate statistics’ (p. 322-sq.)

   (On Google Drive.) You really do not need to read more on the topic than this, as we will very soon delve into something much more powerful and interesting. The important thing to take away from that part of the course is the logic behind statistical significance, which you already got last week from reading some earlier pages out of Gerring and Christenson’s handbook.

## Videos

- Rooduijn _et al._, Basic Statistics Module 2: [‘Correlation and regression’][rooduijn-b2]

  Like our class, this module quickly jumps from linear correlation to (simple) linear regression, which we will come back to next week. Video 2.2 is the one that focuses strictly on correlation, in 7 minutes.

[rooduijn-b2]: https://www.youtube.com/playlist?list=PLyLpEs0x9BnkNHZ8RV9BKRnRSjm_l5jDZ

- Starmer: [‘Pearson’s correlation, clearly explained’][starmer-corr]

  A 20-minute treatment of linear correlation. Longer than the Rooduijn _et al._ one, but possibly easier to follow.

[starmer-corr]: https://www.youtube.com/watch?v=xZ_z8KWkhXE&list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9&index=20

## Optional

- Bueno de Mesquita and Fowler, _[Thinking Clearly with Data. A Guide to Quantitative Reasoning and Analysis][tcwd]_ (Princeton University, 2021)

  (On Google Drive.) If you have to read a single book on the topic of correlation and causation, read this one. Correlation is the topic of only three (excellent) chapters. The rest of the book covers 90% of what you might want to learn about causal inference: regression, samples, (randomised) experiments, regression discontinuity designs, and differences-in-differences. Oh, and there's a bonus section on measurement and quantification at the end.

[tcwd]: https://press.princeton.edu/books/hardcover/9780691214368/thinking-clearly-with-data

- Hijmans, [‘Spatial autocorrelation’][rspatial-corr]

  Very optional reading. It seems to me that it is very often the case that people speak of correlation when looking at either time series (serial correlation, or autocorrelation) or maps (spatial correlation). You might know the former from studying econometrics. This tutorial briefly mentions both, with a focus on the latter, and shows one way to measure it, Moran’s _I_. We will not cover time series at any point in this course, but we will briefly come back to the topic of spatial analysis later on, even though we will probably not have the time to come back to the specific topic of spatial dependence.

[rspatial-corr]: https://rspatial.org/analysis/3-spauto.html

- Hirschman, [‘Stylized Facts in the Social Sciences’][hirschman16] (_Sociological Science_, 2016)

  Free to read online. Let’s pause at that stage of the course: why are we interested in relationships between things, and what are we actually looking to extract from those relationships? Read the article, and possibly [this comment][gelman-sf] on the text (and its [related article][gelman-imbens11]), to get some answers. Trigger warning: contains causal language and some implicit philosophy of science (as do my slides for this session).

- Rohrer, ‘[Thinking Clearly About Correlations and Causation: Graphical Causal Models for Observational Data][rohrer18]’ (_Advances in Methods and Practices in Psychological Science_, 2018)

  Free to read online. For those who are seriously interested in what it means to formulate causal statements from statistical models. The technique ([Judea Pearl](http://bayes.cs.ucla.edu/jp_home.html)'s direct acyclic graphs, a.k.a. DAGs) is not difficult to understand, but they do require a bit more intellectual effort than just checking _p_-values after dumping every covariate in the formula.

- Clark and Berry, _[Models Demystified. A Practical Guide from t-tests to Deep Learning][clark-berry]_, 2024

  Free to read online. For those who are _very_ seriously interested in what it means to formulate causal statements from statistical models -- which you should! A very nice introduction to what is to come in the next sessions, and in more advanced courses.

[clark-berry]: https://m-clark.github.io/book-of-models/
[gelman-sf]: https://statmodeling.stat.columbia.edu/2022/05/24/stylized-facts-in-the-social-sciences/
[gelman-imbens11]: http://www.stat.columbia.edu/~gelman/research/unpublished/reversecausal_13oct05.pdf
[hirschman16]: https://doi.org/10.15195/v3.a26
[rohrer18]: https://doi.org/10.1177/2515245917745629

# 8 (Regression)

## Handbooks

Note that regression models are a _vast_ topic, and that the handbook chapters below will almost certainly not suffice for a full understanding of how it works, and how to perform all the required operations for them, e.g. dummies, interactions, diagnostics and marginal effects. For those, dig into the optional readings of this session.

- Gerring and Christenson, ch. 22: ’Regression’

  (On Google Drive.) The shortest introduction on the topic that I could find. Definitely recommended for everyone.

- Healy, ch. 7: [‘Work with models’][healy-7]

  This chapter shows how to use the `{broom}` package to manipulate model results, as we do in class, and shows how to plot their results in great detail. The end covers working with complex survey data, which we will come back to later. For more ways to plot regression coefficients in R, also take a look at the [`{ggstats}`](https://larmarange.github.io/ggstats/) and [`{dotwhisker}`](https://cran.r-project.org/package=dotwhisker) packages.

[healy-7]: https://socviz.co/modeling.html

- Imai, _Quantitative Social Science_, ch. 4: ‘Prediction’

  (On Google Drive.) A similar one-chapter treatment of linear regression, with slightly different vocabulary, and some R examples. This is very long chapter that spans over 60 pages, but you can focus on the key parts, Sections 4.2, 4.3.2 and 4.3.3, which also cover linear correlation, and interaction terms.

<!-- - Irizarry, ch. 17: -->
<!-- - Irizarry, ch. 18: -->
<!-- A good treatment of simple and multiple linear regression, but you will have to endure baseball statistics in the second chapter. -->
<!-- - (???) Ismay and Kim, ch. 6: [‘Multiple regression’][moderndive-6] -->
<!-- - (???) Ismay and Kim, ch. 10: [‘Inference for regression’][moderndive-10] -->
<!-- [moderndive-6]: https://moderndive.com/6-multiple-regression.html -->
<!-- [moderndive-10]: https://moderndive.com/10-inference-for-regression.html -->

## Videos

<!-- - ~~Bail: [Linear models](https://youtu.be/Ql_vfdAec2Y)~~ -->

- El Khadir: [‘Linear Regression in 2 Minutes’][vexpl-ols]

  From the _Visually Explained_ YouTube channel, which is more focused on machine learning than statistics, hence the language used in the video (e.g. ‘features’ instead of ‘variables’). Ignore the language: start with this, to get the ‘geometry’ behind linear regression.

- U.K. National Centre for Research Methods (NCRM): [‘Multiple Linear Regression’][ncrm-mlr-video]

  A very good 5-minute summary of what linear models will do for you, what they assume, and why you can actually safely break these assumptions in various contexts. The [related Web page on the NCRM website][ncrm-mlr] has much more information, including a very useful glossary.

- Rooduijn _et al._, Inferential Statistics Module 3: [‘Simple regression’][rooduijn-i3]
- Rooduijn _et al._, Inferential Statistics Module 4: [‘Multiple regression’][rooduijn-i4]

  These modules cover simple regression, with a single predictor (independent variable), and multiple regression, with multiple ones. They cover all the basics you need to know (outside of the R code) on the topic.

[vexpl-ols]: https://youtu.be/CtsRRUddV2s
[ncrm-mlr-video]: https://youtu.be/9h77viejtn4
[ncrm-mlr]: https://www.ncrm.ac.uk/resources/online/all/?id=20848
[rooduijn-i3]: https://www.youtube.com/playlist?list=PLyLpEs0x9BnmZFXpKpWgEUMmu1Fv-n_O9
[rooduijn-i4]: https://www.youtube.com/playlist?list=PLyLpEs0x9BnnDik99xLBH1yxkUCL4E7jk

- Silge: [‘Resampling to understand gender in art history textbooks’](https://youtu.be/Ac7V848uBuo)

  A screencast example of how to use bootstrapped statistics in the context of a linear model. Recommended if you dug deep enough into previous resources on regression and bootstrap sampling to want to learn more on both topics, by watchng it in action.

## Optional

There are a lot of optional readings for this session, but they each cover different grounds. Go through the list, and choose one or two at most, depending on your level of familiarity with linear models and interests.

- Caffo, _[Regression Models for Data Science in R](https://leanpub.com/regmods)_ (Leanpub, 2019)

  Free to download. This handbook covers pretty much everything you need to know on regression models, and comes with videos and coded examples. It contains all essential equations, and two chapters on models with binary and count ‘responses’ (dependent variables), which is why I recommend it if you are already familiar enough with linear models but want to revise them and push it a bit further by the same occasion. Otherwise, go with the Hanck _et al._ handbook below for a more compact treatment.

- Gelman et al. _[Regression and Other Stories](https://avehtari.github.io/ROS-Examples/)_ (Cambridge University Press, 2020)

  Everything that we do in this course is done through _frequentist_ inference, but this book will show you that there is another way to think statistically: go through it for an introduction to _Bayesian_ reasoning and inference, an advanced topic on which there is also a [dedicated page on the course wiki](https://github.com/briatte/dsr/wiki/Going-Bayesian).

- Hanck _et al._, ch. 4: [‘Linear regression with one regressor’][hanck-4]
- Hanck _et al._, ch. 6: [‘Regression models with multiple regressors’][hanck-6]
- Hanck _et al._, ch. 9: [‘Assessing studies based on multiple regression’][hanck-9]

  This handbook covers a bit more ground, and also comes with coded examples. Chapter 9 is particularly useful to understand regression diagnostics. I recommend checking the handbook if you are also taking econometrics, and/or are interested in more advanced modelling than what we manage to do in class.

[hanck-4]: https://www.econometrics-with-r.org/4-lrwor.html
[hanck-6]: https://www.econometrics-with-r.org/6-rmwmr.html
[hanck-9]: https://www.econometrics-with-r.org/9-asbomr.html

- Huntington-Klein, _The Effect_ (CRC Press, 2022), ch. 13: [‘Regression’][hk-reg]

  Free to read online. An attempt to cover all of linear (and nonlinear) regression in a single chapter, complete with an extra section on standard error correction, and code for R but also Stata and Python. From an [excellent book][hk-book] that also covers a lot of econometrics (e.g. [fixed effects][hk-fe]) and causal inference (e.g. [instrumental variables][hk-iv], [differences-in-differences][hk-did] and [regression discontinuity designs][hk-rdd]). It goes further than we need for class, but like the Hanck _et al._ handbook, I recommend it for economists especially.

[hk-reg]: https://theeffectbook.net/ch-StatisticalAdjustment.html
[hk-book]: https://theeffectbook.net/ch-StatisticalAdjustment.html
[hk-fe]: https://theeffectbook.net/ch-FixedEffects.html
[hk-did]: https://theeffectbook.net/ch-DifferenceinDifference.html
[hk-iv]: https://theeffectbook.net/ch-InstrumentalVariables.html
[hk-rdd]: https://theeffectbook.net/ch-RegressionDiscontinuity.html

- Kam and Franzese, _[Modeling and Interpreting Interactive Hypotheses in Regression Analysis][kam-franzese07]_ (University of Michigan Press, 2007)

  This book is all about interaction terms in regression models, when to use them, and how to interpret them. See esp. ch. 2 (‘Interactions in Social Science’) and 3 (‘Theory to Practice’).

[kam-franzese07]: https://www.press.umich.edu//206920

- Rodrigues, ch. 6: [‘Statistical models’][mrt-6]

  This chapter covers more than just linear regression: it also mentions other models (in Section 6.7), and provides a brief overview of regularization in [Section 6.8](https://modern-rstats.eu/statistical-models.html#hyper-parameters), and cross-validation in [Section 6.9](https://modern-rstats.eu/statistical-models.html#training-validating-and-testing-models). Read those parts if you are interested in statistical and machine learning.

[mrt-6]: https://modern-rstats.eu/statistical-models.html

- Sanchez and Marzban, ch. 5: [‘Linear regression’][amaw-5]

  This reading clearly shows what the intuition behind linear regression is, and also gives you its mathematical foundations in matrix algebra and a few equations. Skip those if you find them too challenging, and focus on the geometrical insights, which are perfectly understandable on their own.

[amaw-5]: https://allmodelsarewrong.github.io/ols.html

- Schrodt, [‘Seven Deadly Sins of Contemporary Quantitative Political Analysis’][schrodt14] (_Journal of Peace Research_, 2014)

  [Free preprint.][schrodt10] Some hard truths about how (mostly linear) regression is misused in our academic discipline. Any scientific method that gets used a lot will suffer from overuse. This paper is a detailed critique of what form that overuse takes in political science research, and in similar research fields.

[schrodt14]: https://doi.org/10.1177/0022343313499597
[schrodt10]: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1661045

- Shalizi, _[The Truth About Linear Regression][talr19]_ (2019)

  Free to read online. Delivers exactly what it says on the tin: the truth about linear regression, in 406 detailed pages. A much longer version of the Sanchez and Marzban reading above, one might say, with much harder mathematical parts. Check chapter 13 on regression diagnostics in particular.

[talr19]: https://www.stat.cmu.edu/~cshalizi/TALR/

- Silge, [‘Predict childcare costs in US counties with `xgboost` and early stopping’][silge-xgboost] (2023)

  A screencast video that shows how to perform regression within a machine learning workflow, using XGBoost (eXtreme Gradient Boosting). Watch this if you are curious about machine learning, which is performed here with functions from the `{tidymodels}` package bundle.

[silge-xgboost]: https://youtu.be/OMn1WCNufo8

# 9 (Nonlinearity)

## Handbooks

- Hanck _et al._, ch. 8: [’Nonlinear regression functions’][hanck-8]

  This chapter goes back to nonlinearity as it was mentioned in Session 7, when we introduced linear and nonlinear correlation. It shows how to use the insights of that session into regression models, with polynomials and logarithms, and also covers interactions.

[hanck-8]: https://www.econometrics-with-r.org/8-nrf.html

- Hanck _et al._, ch. 11: [’Regression with a binary dependent variable’][hanck-11]

  Covers the full spectrum of models that you need to read about: linear probability models (and their many issues), logit and probit models (focus on probit if you are an economist, ignore it otherwise), and maximum likelihood estimation (MLE).

[hanck-11]: https://www.econometrics-with-r.org/11-rwabdv.html

- Li, Appendix: ‘A Brief Introduction to Analyzing Categorical Data and Finding More Data’

  (On Google Drive.) A 20-page case study of how to perform logistic regression in R, using data from the World Values Survey. The next pages focus on finding more data online: you can skip those.

## Videos

- Hastie and Tibshirani, Statistical Learning 4.2: [‘Logistic Regression’][statlearning-42]
- Hastie and Tibshirani, Statistical Learning 4.3: [‘Multivariate Logistic Regression’][statlearning-43]

  Two videos from an [online course on statistical learning](https://www.statlearning.com/online-course), by [two legends](https://www.youtube.com/watch?v=kr_Be9NVXOM&list=PLoROMvodv4rOzrYsAxzQyHb8n_RWNuS1e&index=17) in the field, whose [book](https://www.statlearning.com/) I will recommend when we come to the topic of classification. The videos are all about understanding the mathematics behind logistic regression, but the authors also have a [lab session][statlearning-4r1] with an example.

[statlearning-42]: https://www.youtube.com/watch?v=kr_Be9NVXOM&list=PLoROMvodv4rOzrYsAxzQyHb8n_RWNuS1e&index=17
[statlearning-43]: https://www.youtube.com/watch?v=1uJVE8bkabc&list=PLoROMvodv4rOzrYsAxzQyHb8n_RWNuS1e&index=18
[statlearning-4r1]: https://www.youtube.com/watch?v=QEUtuHSipNE&list=PLoROMvodv4rOzrYsAxzQyHb8n_RWNuS1e&index=25

- Silge: [‘Fit and predict with logistic regression for bird bath observations in Australia’](https://youtu.be/Ac7V848uBuo)

  A screencast example of how to use logistic regression within a machine learning (ML) workflow, which involves resampling and cross-validation. We do not go into those in class, but watch this if you are curious about ML in general.

- Starmer: [‘Logistic regression’][starmer-logit] (2020)

  A 2-hour treatment of logistic regression, broken down into digestible videos, and complete with a [final one][starmer-logit-r] on how to perform it in R. Highly recommended, especially to beginners: at least watch [the introduction][starmer-logit-intro], which is less than 10 minutes. If you want to go even deeper into the topic, also check the video on [ROC and AUC][starmer-roc], and [how to do it in R][starmer-roc-r] (you can skip the parts on random forests).

[starmer-logit]: https://www.youtube.com/playlist?list=PLblh5JKOoLUKxzEP5HA2d-Li7IJkHfXSe
[starmer-logit-r]: https://www.youtube.com/watch?v=C4N3_XJJ-jU&list=PLblh5JKOoLUKxzEP5HA2d-Li7IJkHfXSe&index=7&t=268s&pp=iAQB
[starmer-logit-intro]: https://www.youtube.com/watch?v=yIYKR4sgzI8&list=PLblh5JKOoLUKxzEP5HA2d-Li7IJkHfXSe&index=1&t=448s&pp=iAQB
[starmer-roc]: https://www.youtube.com/watch?v=4jRBRDbJemM&list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF&index=8
[starmer-roc-r]: https://www.youtube.com/watch?v=qcvAqAH60Yw&list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF&index=9

## Optional

- Boehmke and Greenwell, _Hands-On Machine Learning with R_ (CRC Press, 2020), ch. 5: [‘Logistic regression’][homl-5]

  As the title indicates, this chapter comes from a [machine learning book](https://bradleyboehmke.github.io/HOML/), which means that the vocabulary used will be a bit different than what we have used in class so far. The text will still make sense, at least up to Section 5.5 (and read beyond that section if you are interested in the general logic of machine learning, which we will talk about again later on in the course).

[homl-5]: https://bradleyboehmke.github.io/HOML/logistic-regression.html

- Sanchez and Marzban, ch. 25: [‘Logistic regression’][amaw-25]

  This chapter explains the mathematical underpinnings of logistic regression. Read it to understand why logistic regression is a generalization of what we have covered earlier with linear regression, and to understand how the estimation of the model differs from OLS.

[amaw-25]: https://allmodelsarewrong.github.io/logistic.html

- Vegetti, _[Introduction to Generalized Linear Modeling (GLM)][vegetti17]_ (2017)

  A short course that covers the basics that you will need for this course: logit and probit models (you can skip the parts on probit), Maximum Likelihood Estimation (MLE), and how to interpret (log-)odds, odds ratios and interaction terms. The last set of slides goes beyond our scope by also covering ordinal and multinomial logit. Very much recommended as a 'GLM 101' crash course. Comes with R lab sessions: check out [Day 3][vegetti17-lab3] in particular.

[vegetti17]: https://federicovegetti.github.io/teaching/ecpr_glm/index.html
[vegetti17-lab3]: https://federicovegetti.github.io/teaching/ecpr_glm/lab/Day3_lab.html

# 10 (Surveys)

## Handbooks

- Fugard, _Using R for Social Research_ (2022), ch. 9: [‘Complex surveys’][fugard-9]

  A tutorial that got turned into an online book. The rest of the chapters are also very good, but this one is remarkably clear on how to use survey weights properly.

[fugard-9]: https://inductivestep.github.io/R-notes/complex-surveys.html

- Vegetti, _[Introduction to Survey Statistics][vegetti18]_ (2018)

  A short course that covers survey methods, survey weights and measurement, in 3 sets of compact slides. Very much recommended as a 'Survey 101' crash course. Comes with R lab sessions: check out [Day 2][vegetti18-lab2] in particular.

[vegetti18]: https://federicovegetti.github.io/teaching/heidelberg_2018/
[vegetti18-lab2]: https://federicovegetti.github.io/teaching/heidelberg_2018/lab/sst_lab_day2.html

- Zimmer _et al._, _[Exploring Complex Survey Data Analysis Using R][zimmer]_ (2024)

  A brand new online handbook on survey analysis with the `{survey}` and `{srvyr}` packages. Free to read online.

[zimmer]: https://tidy-survey-r.github.io/tidy-survey-book/

## Videos

- Open University, [‘Opinion polls in a nutshell’](https://www.youtube.com/playlist?list=PLhQpDGfX5e7DKIcSVHcrk3R3YuH7dmtxo) (2015)

  The shortest introduction to the topic that you will be able to watch: the total runtime is 10 minutes at most. Focuses on opinion polls and forecasting.

- Pew Research Center, [‘Survey basics’](https://www.pewresearch.org/topic/methodological-research/survey-basics/) (2018-2019)
  - [‘Can we still trust polls?’](https://www.pewresearch.org/fact-tank/2018/05/14/can-we-still-trust-polls/)
  - [‘Methods 101: How is polling done around the world?’](https://www.pewresearch.org/methods/2019/07/16/video-how-is-polling-done-around-the-world/)
  - [‘Methods 101: Random sampling’](https://www.pewresearch.org/methods/2017/05/12/methods-101-video-random-sampling/)
  - [‘Methods 101: What are nonprobability surveys?’](https://www.pewresearch.org/methods/2018/08/06/video-explainer-what-are-nonprobability-surveys/)
  - [‘Methods 101: Survey question wording’](https://www.pewresearch.org/methods/2018/03/21/methods-101-video-question-wording/)
  - [‘Phone vs. online surveys: Why do respondents’ answers sometimes differ by mode?’](https://www.pewresearch.org/methods/2019/02/07/methods-101-mode-effects/)

  A more detailed series of excellent, very understandable videos, with many more details on survey methodology. From an institute that has extensive experience with running worldwide cross-country surveys.

## Optional

- Damico, [Analyze Survey Data for Free. Forty-Nine Public Microdatasets, One Easy To Type Website][damico]

  The best ever survey data analysis repository.

[damico]: https://asdfree.com/

- Damico, [’Transitioning to R: Replicating SAS, Stata, and SUDAAN Analysis Techniques in Health Policy Data’][damico09-doi] (_R Journal_, 2009)

  [Free to read online.][damico09] A detailed look at how to handle survey weights in different statistical software, with a focus on obtaining identical results in R and in other software packages. Free to read online.

[damico09-doi]: https://doi.org/10.32614/RJ-2009-018
[damico09]: https://journal.r-project.org/archive/2009/RJ-2009-018/index.html

- Gelman, [’Struggles with Survey Weighting and Regression Modeling’][gelman07-doi] (_Statistical Science_, 2007)

  [Free to read online.][gelman07] The first sentence of the article says it all: survey weighting is a mess, and it is hard to correctly use survey weights in any statistical software. The article explains why, and why it is still important to use them.

[gelman07-doi]: https://doi.org/10.1214/088342306000000691
[gelman07]: https://www.stat.columbia.edu/~gelman/research/published/STS226.pdf

- McNamara and Horton, [’Wrangling Categorical Data in R’][mcnamara-horton18-doi] (_The American Statistician_, 2018)

  [Free preprint.][mcnamara-horton18] A lot of survey data come as categorical data. Handling that kind of data in R requires an understanding of factors. This paper covers the basics, using both base R and the `{forcats}` package, which offers a set of helpful functions to deal with that data type.

[mcnamara-horton18-doi]: https://doi.org/10.1080/00031305.2017.1356375
[mcnamara-horton18]: https://arxiv.org/abs/1610.00985

# 11 (Classification)

## Handbooks

Note that some of the ‘handbook’ readings below are not from the course handbooks, but from other sources.

- Baumer _et al._, ch. 12: [‘Unsupervised learning’][baumer-12]

  This chapter covers almost the same topics as we did in class, and contains an interesting example that uses voting data from the Scottish Parliament, which was collected for a senior thesis.

[baumer-12]: https://mdsr-book.github.io/mdsr2e/ch-learningII.html

<!-- - (???) [Zumel and Mount 2019][zumel-mount19], ch. 9 (cited for data) -->
<!-- [zumel-mount19]: https://www.manning.com/books/practical-data-science-with-r-second-edition -->

- James _et al._, _[An Introduction to Statistical Learning][isl]_ (Springer, 2013), ch. 10: ‘Unsupervised Learning’

  (On Google Drive.) A one-chapter introduction to Principal Components Analysis (PCA) and clustering, from an excellent, seminal book that you can [get for free online](https://www.statlearning.com/) (2nd edition, Springer, 2021). Each chapter comes with a notebook that shows the R code and examples featured in the chapter: here's the [notebook for chapter 12](https://hastie.su.domains/ISLR2/Labs/Rmarkdown_Notebooks/Ch12-unsup-lab.html), which used to be chapter 10 in the first edition (I will distribute the first edition chapter because it is a bit shorter). There is also a [translation of the code with the {`tidymodels`} package bundle](https://emilhvitfeldt.github.io/ISLR-tidymodels-labs/).

[isl]: https://link.springer.com/book/10.1007/978-1-4614-7138-7

- Waggoner, _[Modern Dimension Reduction][mdr-book]_ (Cambridge University Press, 2021)

  [Free preprint.][mdr-preprint] A short book on the topic: see ch. 2, which focuses on PCA, in particular. The [full code and data][mdr-github] are also available on GitHub. Cited in the slides.

[mdr-book]: https://www.cambridge.org/core/elements/abs/modern-dimension-reduction/D1506D1D7D51CC4EF375E4633D54F377
[mdr-preprint]: https://arxiv.org/abs/2103.06885
[mdr-github]: https://github.com/pdwaggoner/dimension-reduction-CUP/

- Waggoner, _[Unsupervised Machine Learning for Clustering in Political and Social Research][waggoner20]_ (Cambridge University Press, 2020)

  Another book with lots of well-coded examples: see ch. 2—4 (on clustering, _k_-means, and hierarchical clustering) in particular. Cited in the slides.

[waggoner20]: https://www.cambridge.org/core/elements/unsupervised-machine-learning-for-clustering-in-political-and-social-research/BF62D1E8F6DB3237D5CE524FBFCBA33A

## Videos

- Pew Research Center, [Methods 101: What is machine learning, and how does it work?][pew-ml] (2020)

  A short and very acessible introduction to machine learning, which was mentioned a lot during class.

[pew-ml]: https://www.pewresearch.org/methods/2020/06/04/video-what-is-machine-learning-and-how-does-it-work/

- Savage, [‘The Importance of Class in an Age of Inequality’](https://www.youtube.com/watch?t=2229&v=EsUy3wV7O5A)

  This conference is mentioned in my slides because it goes through a classic graph from Bourdieu’s _Distinction_. The graph is an example of Multiple Correspondence Analysis (MCA), a technique that is useful to reveal latent dimensions, such as social class, in highly dimensional data like survey data on cultural consumption.
  
- Starmer: [Principal Component Analysis (PCA), Step-by-Step][starmer-pca]

  A clear 20-minute explainer on what principal components are. The same channel has [lots of other videos on the topic][starmer-pca-more], as well as on many other techniques that are commonly used in machine learning for dimensionality reduction.

[starmer-pca]: https://www.youtube.com/watch?v=FgakZw6K1QQ&list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF&index=31
[starmer-pca-more]: https://www.youtube.com/c/joshstarmer/search?query=pca

- El Khadir, _Visually Explained_: [Principal Component Analysis (PCA)](https://www.youtube.com/watch?v=FD4DeN81ODY) (in 6 minutes)
- El Khadir, _Visually Explained_: [Support Vector Machine (SVM) in 2 minutes](https://www.youtube.com/watch?v=_YPScrckx28)
- El Khadir, _Visually Explained_: [K-nearest Neighbors (KNN) in 3 min](https://youtu.be/gs9E7E0qOIc)

  Shorter treatments of two common topics in dimensionality reduction and machine learning. The [rest of the channel](https://www.youtube.com/@VisuallyExplained/videos) has more to offer in the same vein.

- Silge: [‘Dimensionality reduction of UN voting patterns’](https://youtu.be/ZByO3D7faPs)

  A screencast example. [Related blog post.](https://juliasilge.com/blog/un-voting/)

- Hastie and Tibshirani, [‘In-depth introduction to machine learning in 15 hours of expert videos’][islr-course]

  The James _et al._ book that I recommended earlier (_[An Introduction to Statistical Learning][islr-book]_) actually comes with an entire [online course][islr-course], from which it emerged. Here's an [index for the videos][islr-course-index], which might possibly be better than the one on the original website, or the one [from YouTube](https://www.youtube.com/playlist?list=PLoROMvodv4rOzrYsAxzQyHb8n_RWNuS1e).

[islr-book]: https://statlearning.com/
[islr-course]: https://www.statlearning.com/online-course
[islr-course-index]: https://www.dataschool.io/15-hours-of-expert-machine-learning-videos/

## Optional

- Breiman, [‘Statistical Modeling: The Two Cultures’][breiman01-doi] (_Statistical Science_, 2001)

  [Free to read online.][breiman01] An article that I will mention in order to explain the different ‘logics’ behind the models that we look at in class.

[breiman01-doi]: https://doi.org/10.1214/ss/1009213726
[breiman01]: https://projecteuclid.org/journals/statistical-science/volume-16/issue-3/Statistical-Modeling--The-Two-Cultures-with-comments-and-a/10.1214/ss/1009213726.full

- Conlen and Hohman, _[The Beginner’s Guide to Dimensionality Reduction][conlen-hohman]_ (2018)

  An excellent interactive visual explanation of the topic. Cited in the slides.

[conlen-hohman]: https://dimensionality-reduction-293e465c2a3443e8941b016d.vercel.app/

- Sanchez and Marzban, ch. 4: [‘Principal Components Analysis’][amaw-4]
- Sanchez and Marzban, ch. 30: [‘Clustering’][amaw-30]
- Sanchez and Marzban, ch. 31: [’_K_-Means’][amaw-31]
- Sanchez and Marzban, ch. 32: [‘Hierarchical Clustering’][amaw-32]

  More detailed chapters on the various methods covered in the James _et al._ reading. Those chapters are very well illustrated, not with R examples, but with actual illustrations that explain the logic followed by the different methods and algorithms covered.

[amaw-4]: https://allmodelsarewrong.github.io/pca.html
[amaw-30]: https://allmodelsarewrong.github.io/clustering.html
[amaw-31]: https://allmodelsarewrong.github.io/kmeans.html
[amaw-32]: https://allmodelsarewrong.github.io/hclus.html

# 12 (Extensions)

## Handbooks

This section is split by topic.

On spatial analysis:

- Baumer _et al._, ch. 17: [‘Working with geospatial data’][baumer-17]
- Baumer _et al._, ch. 18: [‘Geospatial computations’][baumer-18]

  Two very efficient chapters to get familiar with the basics.

[baumer-17]: https://mdsr-book.github.io/mdsr2e/ch-spatial.html
[baumer-18]: https://mdsr-book.github.io/mdsr2e/ch-spatial2.html

- Healy, ch. 7: [‘Draw maps’](https://socviz.co/maps.html#maps)

  This chapter was already mentioned in Week 4 (on visualization). Contains many very well-coded examples.

- Pebesma and Bivand, _[Spatial Data Science](https://r-spatial.org/book/)_ (2022)

  An online book coauthored by the author of the `{sf}` and `{stars}` packages that we used in class.

- Lovelace _et al._, _[Geocomputation with R](https://r.geocompx.org/)_ (CRC Press, 2022)

  Free to read online. A fairly advanced book on spatial analysis, with useful chapters on its application in e.g. ecology and transportation.

- Jung, _[Spatial Analysis with R](https://chiajung-yeh.github.io/Spatial-Analysis/)_ (2023)

  An online tutorial that covers every aspect of manipulating spatial data in R, through the `{sf}` package.

- Moraga, _[Spatial Statistics for Data Science: Theory and Practice with R](https://www.paulamoraga.com/book-spatial/)_ (2023)

  Free to read online. Yet another online book that covers all of the basics, from using `{sf}` data to drawing maps to estimating spatial models with areal data. Includes a chapter on plotting raster and vector data with the `{terra}` package.

On text analysis:

- Ornstein, _[Text as Data][ornstein22]_ (2022)

  An online course/book companion for Grimmer _et al._'s _[Text as Data][grimmer21]_ (Princeton University Press, 2021).

[ornstein22]: https://joeornstein.github.io/text-as-data/
[grimmer21]: https://press.princeton.edu/books/hardcover/9780691207544/text-as-data

- Silge and Robinson, _[Tidy Text Mining](https://www.tidytextmining.com/)_ (O'Reilly, 2022)

  Free to read online. The book that we kind of followed in class, except for the final chapter on topic models.

- Hvitfeldt and Silge, _[Supervised Machine Learning for Text Analysis in R][smltar]_ (CRC Press, 2022)

  Free to read online. A machine learning approach to text mining, with an entire section on ‘deep learning’ through neural networks. Check it out if you are curious about large language models like ChatGPT, for instance: this is pretty much how they work. (On that topic, see also [this explainer](https://victorzhou.com/blog/intro-to-neural-networks/), and this [example of how to build such a model](https://mohitatgithub.github.io/2018-04-03-Introduction-to-Language-Models/). Both posts use Python.)

[smltar]: https://smltar.com/

On going further with R:

- Baumer _et al._, _[Modern Data Science with R](https://mdsr-book.github.io/mdsr2e/)_ (2nd ed., CRC Press, 2021)

  Free to read online. The book covers the same topics as the course (and was assigned to some of its sessions), but it pushes a bit deeper into each of them, with some bonus chapters on SQL databases, geospatial models and network data. If I had to recommend a single book to read in full after taking the course, it would be that one.

- Boehmke and Greenwell, _[Hands-On Machine Learning with R][homl]_ (CRC Press, 2020)

  Free to read online. A book that covers many of the topics that we covered in class (Sessions 8, 9 and 11 especially), plus many more, all from a machine learning perspective. Very much recommended if you are curious about ML methods and algorithms.

[homl]: https://bradleyboehmke.github.io/HOML/

- Kuhn and Silge, _[Tidy Modeling with R](https://www.tmwr.org/)_ (O'Reilly, 2023)

  Free to read online. A book that introduces the `{tidymodels}` package bundle, which allows to fit many statistical and machine learning models (as also shown through Julia Silge's excellent videos).

## Videos

On text analysis:

- Bail: [An Introduction to Text Analysis](https://youtu.be/pLsC4UyzX_U)
- Bail: [Text Analysis Basics](https://youtu.be/TAlO-5NJB7I)
- Bail: [Dictionary-Based Text Analysis](https://youtu.be/wSIi2ZRKjaE) (covers TF-IDF)
- Bail: [Text Networks](https://youtu.be/-2dBI2ULcQw)
- Bail: [Topic Models](https://youtu.be/IUAHUEy1V0Q)

  A short course offered by the Summer Institute in Computational Social Science ([SICSS](https://sicss.io/)), from which we got the ’R Boot Camp’ videos cited earlier in the course.

- Silge: [‘Topic modeling for Spice Girls lyrics’](https://youtu.be/2i0Cu8MMGRc)

  A fun and accessible screencast example of topic modelling.

On spatial analysis:

- Silge: [‘Spatial resampling to understand drought in Texas’](https://youtu.be/l-CfniOBDBc)

  A screencast that goes into a topic that not mentioned in class: spatial resampling, a method that aims at controlling for spatial correlation. Check out [her other videos](https://www.youtube.com/@JuliaSilge/videos) too! I cannot recommend them enough.

## Optional

- Various authors, [CRAN Task Views](https://cran.r-project.org/web/views/)

  Lists of carefully selected R packages to perform lots of tasks. Check the ones on e.g. [econometrics][cran-tv-econ], [spatial analysis][cran-tv-spatial], and [Web technologies][cran-tv-web] (the latter being especially useful for e.g. advanced Web scraping).

[cran-tv-econ]: https://cran.r-project.org/web/views/Econometrics.html
[cran-tv-spatial]: https://cran.r-project.org/web/views/Spatial.html
[cran-tv-web]: https://cran.r-project.org/web/views/WebTechnologies.html

- Bryan _et al._, _[Happy Git with R](https://happygitwithr.com/)_ (n.d.)

  Pretty much all you need to know to use Git (and GitHub) from R (and RStudio), in an easy-to-read online tutorial.

- RStudio/Posit, [R Markdown](https://rmarkdown.rstudio.com/)
- RStudio/Posit, [Quarto](https://quarto.org/)

  Documentation pages for the two main technologies that will allow you to produce reports, slides and other documents with a mix of text, R code, figures and tables.

- Briatte, [Going with Python](https://github.com/briatte/dsr/wiki/Going-with-Python)

  The wiki page where I provide a few pointers on how to learn data science with Python. Already recommended in Session 1.

- Briatte, [Going Bayesian](https://github.com/briatte/dsr/wiki/Going-Bayesian)

  The wiki page where I provide a few pointers on how to learn Bayesian data analysis, using R. I might have mentioned Bayesian reasoning and Bayesian models at a few points during the course. There was no time for us to cover it, but it might ([just might](https://www.johndcook.com/blog/2023/04/23/confidence-interval/)) serve you well to learn about it if you go deeper into statistical analysis in the future.

## Bonus: Learning more R

Interested in learning more R, either through courses or by self-teaching it to yourself? Try this:

- If your university course catalogue does not have something on offer, the Summer Institute in Computational Social Science ([SICSS](https://sicss.io/)) offers R training through summer schools. This is one efficient way to continue learning data science in the near future, especially if you are interested in scientific research (similar workshops exist in the context of scientific conferences).

- There are lots of online courses that use R to teach data science or quantitative methods applied to various disciplines. For a list of examples, go to the course wiki and check the [other similar courses](https://github.com/briatte/dsr/wiki/elsewhere) listed there. Many of them have detailed examples and lecture notes.

- Additional online data science course are offered through commercial providers, which can deliver course completion certificates. Take a look, for instance, at Rafael Irizarry's [Professional Certificate in
Data Science at edX](https://www.edx.org/professional-certificate/harvardx-data-science), at the [Google Data Analytics course at Coursera](https://www.coursera.org/professional-certificates/google-data-analytics), and at Jeff Leek's Advanced Data Science course, formerly offered [at DataCamp](http://jtleek.com/advdatasci/), now offered [at Coursera](https://www.coursera.org/specializations/data-science-foundations-r).

- For very focused/specific learning, and if you are comfortable with code, head over to [GitHub](https://github.com/), which I mentioned in class, and search for example R code using specific packages. The trick is to use the [`language:r`](https://github.com/search?q=language%3Ar) search term. This is a more advanced way to find real-world examples of how to use very specific functions/models.

## Bonus: Keeping up with R

Interested in following R news outside of a classroom environment? Try the following:

- The [R Weekly](https://rweekly.org/) and [R Views](https://rviews.rstudio.com/) blogs offer an easy way to hear about new R packages and tutorials.
- R users hold annual conferences: see [rstudio::conf](https://www.rstudio.com/tags/rstudioconf/), now [posit::conf](https://posit.co/conference/), and regional [useR](https://www.r-project.org/conferences/) meetings.
- Twitter has a popular [`#rstats` hashtag](https://twitter.com/search?q=%23rstats) to identify R content.

## Bonus: Various things

Just a bunch of extra stuff that was mentioned in class or in the emails, often more than once:

- Cohen, [‘What is life expectancy’](https://youtu.be/i8Fkr-1S6Ac) (2021)

  We looked at life expectancy several times in class, but you might still be confused about what it really is -- most people are. The very short answer is that life expectancy is a _model_, built out of something called _cohorts_ and _life tables_. Watch this video, which lasts less than 7 minutes, for a perfect explanation.

- Hout, [‘America’s Liberal Social Climate and Trends: Change in 283 General Social Survey Variables between and within US Birth Cohorts, 1972–2018’][hout21] (_Public Opinion Quarterly_, 2021)

  Free to read online. I mention Age-Period-Cohort (APC) effects in almost all of my courses. Read this paper to understand why there are so important. It focuses on the US, but APC effects are just as important [in France][tiberj17] and elsewhere.

[hout21]: https://doi.org/10.1093/poq/nfab061
[tiberj17]: https://www.cairn.info/les-citoyens-qui-viennent--9782130785552.htm

- Zimmer and Collins, [‘What Do Vaccine Efficacy Numbers Actually Mean?’][nyt-ci] (_New York Times_, 2021)

  Will this course help you to better understand the news? Yes it will. Here's an example. (Link found thanks to Lucy d'Agostino McGowan, [on Twitter](https://twitter.com/LucyStats/status/1367629174672928770).)

[nyt-ci]: https://www.nytimes.com/interactive/2021/03/03/science/vaccine-efficacy-coronavirus.html

P.S. Oh, and here's the [Spotify playlist](https://open.spotify.com/playlist/5fIdvhP7CWyBc8xz6iMBXh) for the course.
