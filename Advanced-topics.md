_Draft notes for an advanced version of the course. The syllabus already mentions some of the topics that were excluded due to time constraints._

- 2 'intro' sessions to get started again
- 3 more sessions on data
- 4 more sessions on models (with refreshers in the first one)
- 3 'extra' session on text, networks and space

See 'problems' at the end.

## 1. Setup

- R (IDE: RStudio)
- Python (IDE: Jupyter notebooks)
- Shell scripting in RStudio

## 2. Workflow

- Dynamic documents with R
  - R Markdown
  - Quarto
- Versioning
  - Git within RStudio
  - GitHub

# Part 1. Data

## 3. Advanced data manipulation

- Wrangling
  - More merging and pivoting
  - Row-wise operations
  - [New `{dplyr}` 1.1.0 functions](https://pinboard.in/u:phnk/b:c2a846defb62)
  - [Vectorization, iteration, mapping onto lists](https://mdsr-book.github.io/mdsr2e/ch-iteration.html)
- Special data types
  - Factors and labelled data with `{labelled}`
  - Time series with `{tsibble}` and windowed functions
  - Simple features with `{sf}`

## 4. Databases

- SQL etc. with `{dbplyr}` and friends
- Passing mentions of big data technology

## 5. APIs and Web scraping

- Example APIs with `{httr}`
- Web scraping with `{rvest}`

# Part 2. Models

## 6. Linear and nonlinear models

- Refresher on linear models
- Refresher on logit and MLE
- Ordered logit with `MASS::polr`
- Multinomial logit with `nnet::multinom` and `{mlogit}`
- Count models, Beta regression

## 7. Panel data

- standard error corrections ([linear sandwiches](https://vgherard.github.io/posts/2023-05-14-model-misspecification-and-linear-sandwiches/))
- FE with `{fixest}`
- RE with `{plm}`

## 8. Mixed models

- How it works
- Estimation with `{lme4}`
- Bayesian estimation with `{brms}`

## 9. Time series

- Forecasting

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

Problems:

- Nothing on many interesting models
  1. survival analysis
  2. RDD
  3. IV
  4. Synthetic controls
  5. PCA-style stuff -- CA, MCA, etc.
- Nothing on ML (should probably be its own project, centred on `tidymodels`)
  - learning via [L1/L2 regularization](https://mdsr-book.github.io/mdsr2e/ch-learningI.html#sec:regularization)
  - random forests
  - gradient-boosted trees
  - etc.
- Nothing on JS libraries (fair enough)
  - interactive graphics
  - Shiny
  - maps with Leaflet
  - 3D renderers
