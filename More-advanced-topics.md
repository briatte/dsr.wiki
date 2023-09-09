Here are some of the topics that the course does _not_ cover due to time constraints.

## Models

1. __Regression models for ordinal, multinomial and count data__, à la [Long and Freese 2014][long-freese14], but using R instead of Stata
2. __Regression models for panel data__ (fixed and random effects, standard error clustering) and other [Wooldrige-type econometrics][heiss20]
3. __Regression models for hierarchical data__ (a.k.a. mixed/multilevel models), using [Gelman _et al._ 2022][raos] and Bayesian estimators
4. __Event/duration data through event history/survival analysis__, using [Mills 2010][mills10] or something more recent
5. [Natural experiments][dunning12] and [causal inference][varian15] via RDD, DiD and IV designs
6. Time series and forecasting, à la [Hyndman and Athanasopoulos 2021][fpp21]

[dunning12]: https://www.cambridge.org/gb/academic/subjects/social-science-research-methods/qualitative-methods/natural-experiments-social-sciences-design-based-approach
[fpp21]: https://otexts.com/fpp3/
[heiss20]: http://www.urfie.net/
[long-freese14]: https://www.stata.com/bookstore/regression-models-categorical-dependent-variables/
[mills10]: https://www.melindacmills.com/teaching-materials
[raos]: https://avehtari.github.io/ROS-Examples/
[varian15]: https://people.ischool.berkeley.edu/~hal/Papers/2015/cause03.pdf

## Tools

1. Dynamic documents a.k.a. notebooks (R Markdown, Quarto, Jupyter)
2. Versioning via Git/GitHub
3. APIs and Web scraping (featured as bonus in the readings)
4. SQL and databases (featured as bonus in the readings)
5. Shell scripting

# Draft notes for an advanced course

- 2 intro sessions, basics + more advanced stuff (notebooks, shell)
- 2 more sessions on data
- 5 more sessions on models (with refreshers in the first one)
- 3 'extra' session on text, networks and space

See 'problems' at the end.

# Part 1. Data

## 3. Advanced data manipulation

- Wrangling
  - More merging and pivoting
  - Row-wise operations
  - [New `{dplyr}` 1.1.0 functions](https://pinboard.in/u:phnk/b:c2a846defb62) ([new `{tidyverse}` stuff](https://github.com/mine-cetinkaya-rundel/whats-new-in-tidyverse-2023/blob/main/outline.md) in general)
  - [Vectorization, iteration, mapping onto lists](https://mdsr-book.github.io/mdsr2e/ch-iteration.html)
- Special data types
  - Factors and labelled data with `{labelled}`
  - Time series with `{tsibble}` and windowed functions
  - Simple features with `{sf}`
- Databases
  - SQL etc. with `{dbplyr}` and friends
  - SQL from the command line, e.g. Postgres -- see [this book](https://github.com/anthonydb/practical-sql-2)
  - Passing mentions of big data technology

## 4. APIs and Web scraping

- Example APIs with `{httr}`
- Web scraping with `{rvest}`

# Part 2. Models

## 5. Linear and nonlinear models

OLS and logit, plus ordinal, multinomial and count data, à la [Long and Freese][long-freese14], but using R instead of Stata.

[long-freese14]: https://www.stata.com/bookstore/regression-models-categorical-dependent-variables/

[Heiss 2020][heiss20] covers everything.

[heiss20]: http://www.urfie.net/

- Refresher on linear models
- Refresher on logit and MLE
- Ordered logit with `MASS::polr`
- Multinomial logit with `nnet::multinom` and `{mlogit}`
- Count models, Beta regression

## 6. Panel data, clustered standard errors, fixed and random effects

Fixed and random effects, standard error clustering, and other [Wooldrige-type econometrics][heiss20]. Use [Heiss 2020][heiss20] again, and [Zorn 2023](https://github.com/PrisonRodeo/GSERM-Panel-2023/).

- [Linear sandwiches](https://vgherard.github.io/posts/2023-05-14-model-misspecification-and-linear-sandwiches/) and the like.
- FE with `{fixest}`
- RE with `{plm}`

Teachable example: Swiss et al., ["Does Critical Mass Matter? Women’s Political Representation and Child Health in Developing Countries"][swiss12], 2012

[swiss12]: http://www.ucs.mun.ca/~lswiss/pdf/swissfallonburgos2012.pdf

## 7. Natural experiments, causal inference etc.

[Natural experiments][dunning12] and [causal inference][varian15]. [This course](https://github.com/UChicago-pol-methods/plsc-30600-causal-inference) has excellent slides and lots of interesting examples in the labs (and assignments). [This other one](https://github.com/UChicago-pol-methods/plsc-40502-statistical-models) might also have more.

[dunning12]: https://www.cambridge.org/gb/academic/subjects/social-science-research-methods/qualitative-methods/natural-experiments-social-sciences-design-based-approach
[varian15]: https://people.ischool.berkeley.edu/~hal/Papers/2015/cause03.pdf

- Regression-discontinuity (RDD)
- Differences-in-differences ('diff-in-diff')
- Instrumental-variables designs
- Synthetic controls ([`{gsynth}`](https://cran.r-project.org/package=gsynth))

## 8. Mixed models

Hierarchical data (mixed/multilevel models), using [Gelman _et al._ 2022][raos] and Bayesian estimators

- How it works
- Estimation with `{lme4}`
- Bayesian estimation with `{brms}`

[raos]: https://avehtari.github.io/ROS-Examples/

## 9. Time series

References:

- Use [Heiss 2020][heiss20] again.
- Hanck _et al._, _[Introduction to Econometrics with R][hanck23]_ (2023)
- Hyndman and Athanasopoulos, _[Forecasting: Principles and Practice](https://otexts.com/fpp3/)_ (2021)

Topics:

- Basics, serial correlation and autoregression
- Forecasting
- GAMs with [`{gratia}`](https://cran.r-project.org/package=gratia)
- Changepoint detection

# Part 3. Extras

## 10. Networks

- Data
- Viz
- Models (ERGMs)

## 11. Text

- Data
- Models (topic models)

## 12. Space

- Maps
- Spatial dependence

---

# Problems

Nothing on many interesting models:

- Event/duration data through event history/survival analysis, using [Mills 2010][mills10] or something more recent
  - Possible example: Swiss, Fallon - Women’s Transnational Activism, Norm Cascades, and Quota Adoption in The Developing World (2017)
  - Possible example: Hughes - Windows of Political Opportunity- Institutional Instability and Gender Inequality in the World's National Legislatures (2007)
- PCA-style stuff -- CA, MCA, etc.

[mills10]: https://www.melindacmills.com/teaching-materials

Nothing on ML (should probably be its own project, centred on `tidymodels`)

- https://bradleyboehmke.github.io/HOML/
- https://www.tmwr.org/

In almost random order:

1. Setup
2. Workflow: training, CV
3. Learning via [L1/L2 regularization](https://mdsr-book.github.io/mdsr2e/ch-learningI.html#sec:regularization)
4. Random forests
5. CART, gradient-boosted trees
6. KNN
7. SVM
8. PCA
9. ...
10. ...
11. ...
12. ...

~~Nothing on JS libraries~~ (fair enough):

- interactive graphics
- Shiny ([cool example](https://github.com/gastonstat/wellness-correspondence-analysis/blob/main/app.R))
- maps with Leaflet
- 3D renderers
