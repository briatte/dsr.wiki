For those of you who are interested in going in that direction, which I only vaguely allude to in class due to lack of time and very limited personal practice with Bayesian models.

First, an excellent video introduction by Rasmus Bååth (2017):

- Introduction to Bayesian Data Analysis - part 1: [What is Bayes?](https://youtu.be/3OJEae7Qb_o)
- Introduction to Bayesian Data Analysis - part 2: [Why use Bayes?](https://youtu.be/mAUwjSo5TJE)
- Introduction to Bayesian Data Analysis - part 3: [How to do Bayes?](https://youtu.be/Ie-6H_r7I5A)

Second, a few posts by John D. Cook that do a good job at capturing the philosophy of Bayesian theory:

- [Can you have confidence in a confidence interval?](https://www.johndcook.com/blog/2023/04/23/confidence-interval/)
- [A Bayesian approach to proving you’re human](https://www.johndcook.com/blog/2024/03/28/bayesian-captcha/)
- [First names and Bayes’ theorem](https://www.johndcook.com/blog/2023/04/02/first-names-and-bayes-theorem/)
- [A Bayesian approach to pricing](https://www.johndcook.com/blog/2022/02/12/bayesian-pricing/)

## Courses and handbooks

Richard McElreath, _[Statistical Rethinking. A Bayesian Course with Examples in R and Stan](https://xcelab.net/rm/statistical-rethinking/)_ (2023)

> Full course (with carefully assembled videos) and book, with examples in many languages, but primarily R. Free online.

Alicia A. Johnson, Miles Q. Ott and Mine Dogucu, _[Bayes Rules! An Introduction to Applied Bayesian Modeling](https://www.bayesrulesbook.com/)_ (CRC Press, 2021)

> Pretty much everything you need to know to fit Bayesian models. Free online.

Andrew Gelman, Jennifer Hill and Aki Vehtari, _[Regression and Other Stories](https://avehtari.github.io/ROS-Examples/)_ (Cambridge University Press, 2020)

> Authoritative treatment of regression models, using Bayes, R and [Stan][stan].

A. Solomon Kurz, _[Doing Bayesian Data Analysis in `brms` and the tidyverse](https://bookdown.org/content/3686)_ (2023)

> Translation of the code from the second edition of John K. Kruschke’s _Doing Bayesian Data Analysis_. Free online.

A. Solomon Kurz, _[Statistical Rethinking with `brms`, `ggplot2`, and the tidyverse: Second edition](https://bookdown.org/content/4857)_ (2023)

> Translation of the code from the second edition of Richard McElreath’s _Statistical Rethinking_. Free online.

A. Solomon Kurz, _[Applied Longitudinal Data Analysis in `brms` and the tidyverse](https://bookdown.org/content/4253/)_ (2023)

> Translation of the examples and figures from Singer and Willett’s classic _Applied longitudinal data analysis: Modeling change and event occurrence_. Free online.

## Guides

Andrew Gelman _et al._, "[Bayesian Workflow](https://arxiv.org/abs/2011.01808)", 2020

> A very detailed 77-page guide on what it means to fit Bayesian models, from model selection to comparing models (and, occasionally, giving up because of computational issues).

## Packages

- [`rstanarm`](https://cran.r-project.org/package=rstanarm) (interface for [Stan][stan])
- [`brms`](https://cran.r-project.org/package=brms) (also uses [Stan][stan] under the hood)
- [`tidybayes`](https://cran.r-project.org/package=tidybayes) (helpers for models fitted with [Stan][stan] and other solutions)

[stan]: https://mc-stan.org/

---

Sources:

- https://pinboard.in/u:phnk/t:stats:bayesian/
- https://threadreaderapp.com/thread/1093264373274083336.html
