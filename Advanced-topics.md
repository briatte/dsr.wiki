_Draft notes for an advanced version of the course. The syllabus already mentions some of the topics that were excluded due to time constraints._

## 1. Data manipulation (would deserve an extra session)

- Factors, more in depth
- More merging and pivoting
- Row-wise operations
- [New `{dplyr}` 1.1.0 functions](https://pinboard.in/u:phnk/b:c2a846defb62)

## 2. Surveys

- Labelled data with `{labelled}` (treated in passing; related to the point above re: factors)
- Survey weights

## 3. Data -- Databases

- SQL etc. with `{dbplyr}` and friends
- Passing mentions of big data technology

## 4. Data -- APIs and Web scraping

- `{rvest}`, `{httr}` etc.

## 5. Models -- Logit beyond logit

- Refresher on logit and MLE
- Ordered logit with `MASS::polr`
- Multinomial logit with `nnet::multinom` and `{mlogit}`

## 6. Models -- Panel data

- FE with `{fixest}`
- RE with `{plm}`
- standard error corrections ([linear sandwiches](https://vgherard.github.io/posts/2023-05-14-model-misspecification-and-linear-sandwiches/))

## 7. Models -- mixed models

- How it works
- Estimation with `{lme4}`
- Bayesian estimation with `{brms}`

## 8. Other tools -- CVS

- Git within RStudio
- GitHub

## 9. Other tools -- Dynamic documents

- R Markdown
- Quarto

## 10. Networks

- Data
- Viz
- Models (ERGMs)

## 11. Text

- Data
- Models (topic models)

## 12. JavaScript visualization libraries

- interactive graphics, with a mention of Shiny
- maps with Leaflet
- 3D renderers

---

So, basically, this advanced course could be, over 12 sessions:

- 2 'refresher' sessions to get started again
  - introduce Git/GitHub
  - introduce R Markdown
- 4 more sessions on data
- 1 'refresher' session on (linear) models
- 3 more sessions on models (with a refresher on logit in the first one)
- 1 'extra' session on text
- 1 'extra' session on networks

Problems:

- Still no space for more than a single session on text 
- Still no space for more than a single session on networks
- Nothing more advanced on maps
- Nothing on JS libraries (fair enough)

… And this would also still neglect:

1. Some advanced models and research designs, e.g. count data, survival analysis, RDD and IV
2. More detailed PCA-style stuff -- CA, MCA, etc.
3. ML, which should probably be its own project, centred on `tidymodels`, covering random forests, gradient-boosted trees, etc.