Here are some of the topics that the course does _not_ cover due to time constraints. Most of them (though not _all_ of them) are covered in [More Data Science with R](https://github.com/briatte/mdsr), the natural follow-up to this course, which takes place next semester.

# Part 1. Introduction 

## 1. Software

- Python
- Shell scripting
- ~~Compiled languages, with passing mention of `{Rcpp}`~~

## 2. Workflow

- Dynamic documents a.k.a. notebooks (R Markdown, Quarto, Jupyter)
- Versioning via Git/GitHub

# Part 2. Data

## 3. Data manipulation

- Wrangling
  - Pivoting
  - [New `{dplyr}` functions](https://pinboard.in/u:phnk/b:c2a846defb62), incl. complex joins and row-wise operations
  - [Vectorization, iteration, mapping onto lists](https://mdsr-book.github.io/mdsr2e/ch-iteration.html)
- Special data types
  - Factors and labelled data with `{labelled}`
  - Time series with `{tsibble}` and windowed functions
  - Simple features with `{sf}`
- Databases
  - SQL etc. with `{dbplyr}` and friends
  - SQL from the command line, e.g. Postgres -- see [this book](https://github.com/anthonydb/practical-sql-2)
  - Passing mentions of big data packages

## 4. APIs and Web scraping

- HTTP, `GET` and `POST`, user agents
- Example APIs with `{httr}`
- Web scraping with `{rvest}`

# Part 3. Models

## 5. Linear and nonlinear models

OLS and logit, plus ordinal, multinomial and count data, à la [Long and Freese][long-freese14], but using R instead of Stata. [Heiss 2020][heiss20] covers everything.

[long-freese14]: https://www.stata.com/bookstore/regression-models-categorical-dependent-variables/
[heiss20]: http://www.urfie.net/

- Refresher on linear models
- Refresher on logit and MLE
- Ordered logit with `MASS::polr`
- Multinomial logit with `nnet::multinom` and `{mlogit}`
- Count models, Beta regression
- Reminder on survey weights

## 6. Panel models

Fixed and random effects, standard error clustering, and other [Wooldrige-type econometrics][heiss20]. Use [Heiss 2020][heiss20] again, and [Zorn 2023](https://github.com/PrisonRodeo/GSERM-Panel-2023/).

- [Linear sandwiches](https://vgherard.github.io/posts/2023-05-14-model-misspecification-and-linear-sandwiches/) and the like
- FE with `{fixest}`
- RE with `{plm}`

Teachable example: Swiss et al., ["Does Critical Mass Matter? Women’s Political Representation and Child Health in Developing Countries"][swiss12], 2012

[swiss12]: http://www.ucs.mun.ca/~lswiss/pdf/swissfallonburgos2012.pdf

## 7. Multilevel models

Hierarchical data and mixed models, using [Gelman _et al._ 2022][raos] and Bayesian estimators.

- How it works
- Estimation with `{lme4}`
- Bayesian estimation with `{brms}`

[raos]: https://avehtari.github.io/ROS-Examples/

## 8. Natural experiments

A session on [natural experiments][dunning12] and [causal inference][varian15], but focused on a single technique in the workshop hour.

[This course](https://github.com/UChicago-pol-methods/plsc-30600-causal-inference) has excellent slides and lots of interesting examples in the labs (and assignments). [This other one](https://github.com/UChicago-pol-methods/plsc-40502-statistical-models) might also have more.

[dunning12]: https://www.cambridge.org/gb/academic/subjects/social-science-research-methods/qualitative-methods/natural-experiments-social-sciences-design-based-approach
[varian15]: https://www.pnas.org/doi/pdf/10.1073/pnas.1510479113

- Notes on causal inference, DAGs, ‘natural’ experiments, survey experiments
- Overview of RDD, DiD, IV designs
- Demo: synthetic controls ([`{gsynth}`](https://cran.r-project.org/package=gsynth))

## 9. Time series

References:

- Use [Heiss 2020][heiss20] again.
- Hanck _et al._, _[Introduction to Econometrics with R][hanck23]_ (2023)
- Hyndman and Athanasopoulos, _[Forecasting: Principles and Practice][fpp21]_ (2021)

[fpp21]: https://otexts.com/fpp3/
[hanck23]: https://www.econometrics-with-r.org/

Topics:

- Basics, serial correlation and autoregression
- Forecasting
- GAMs with [`{gratia}`](https://cran.r-project.org/package=gratia)
- Changepoint detection

# Part 4. Extras

## 10. Networks

- Data
- Viz
- Models (ERGMs)

## 11. Text

- Data
- Models (LDA, topic models)

## 12. Space

- Maps
- Spatial dependence

---

# Unlisted stuff

## 13. Event/duration data

Event history/survival analysis, using [Mills 2010][mills10] or something more recent, like this [forthcoming handbook chapter](https://github.com/mimshiran/survival-analysis-R) that comes with its own example(s).

Possible examples:

- Swiss and Fallon, "Women’s Transnational Activism, Norm Cascades, and Quota Adoption in The Developing World" (2017)
- Hughes, "Windows of Political Opportunity: Institutional Instability and Gender Inequality in the World's National Legislatures" (2007)

[mills10]: https://www.melindacmills.com/teaching-materials

## 14. Machine learning

… with `tidymodels`.

- https://bradleyboehmke.github.io/HOML/
- https://www.tmwr.org/

Could be its own course. In almost random order:

1. Setup
2. Workflow: training, CV
3. Learning via [L1/L2 regularization](https://mdsr-book.github.io/mdsr2e/ch-learningI.html#sec:regularization)
4. [SVD and PCA](https://mdsr-book.github.io/mdsr2e/ch-learningII.html#dimension-reduction)
5. Correspondence analysis (CA, MCA)
6. Random forests
7. CART, gradient-boosted trees
8. KNN
9. SVM
10. ...
11. ...
12. ...

## 15. JavaScript libraries

- interactive graphics, d3.js, Observable
- Shiny ([cool example](https://github.com/gastonstat/wellness-correspondence-analysis/blob/main/app.R))
- maps with Leaflet
- 3D renderers
