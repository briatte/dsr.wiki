- [Principles](#principles)
- [References](#references)
- [Courses](#courses)
- [Axioms](#axioms)
- [Claims](#claims)

# Principles

- __No synthetic data, no toy data__ ([e.g. Iris](http://notstatschat.tumblr.com/post/155194690691/the-iris-data)). 100% real-world data with either one (counts, timelines) or _many_ dimensions (text, surveys).

# References

Not listed in the syllabus:

- Hardin, J. _et al._ 2015. [Data Science in Statistics Curricula: Preparing Students to `Think with Data’.](http://www.tandfonline.com/doi/full/10.1080/00031305.2015.1077729) _The American Statistician_.
- Imai, K. 2015. [How to Teach Quantitative Methods to Social Science Students: The Princeton Experience.](http://imai.princeton.edu/talk/files/Q-Step15.pdf) Q-Step Programme Symposium, Warwick.
- Schindler, M. 2014. [In Defense of Imprecision: Why Traditional Approaches to Data Visualization are Changing.](http://www.slideshare.net/freshdatabos/14-1105-markschindlerdatavizbostondatafest) Boston Data Festival.

# Courses

Listed in the syllabus:

- Irizarry, R. and Hicks, S. [Introduction to Data Science.](https://datasciencelabs.github.io/)
- Freeman, M. [INFO-201, Technical Foundations of Informatics](https://github.com/info-201)
- Leek, J.T. [Advanced Data Science](http://jtleek.com/advdatasci/)

Additional courses of interest:

- Lassen, D.D. and Barfort, S. [Social Data Science 2015](https://sebastianbarfort.github.io/sds/)
- Lassen, D.D. and Barfort, S. [Social Data Science 2016](https://sebastianbarfort.github.io/sds_summer/) (summer school, no slides)
- Berens, P. [R for Biostatistics](https://github.com/philippberens/R_for_biostatistics) (in one week)
- Freeman, M. [INFO-343, Client-Side Web Development](https://github.com/info343c-a16/)
- Imai, K. [QSS](https://github.com/kosukeimai/qss) and [QSS-swirl exercises](https://github.com/kosukeimai/qss-swirl)
- Shalizi, C. [uADA 2016](http://www.stat.cmu.edu/~cshalizi/uADA/16/)

# Axioms

1. Most people understand the difference between **percentages and percentage points**, but cannot explain it.
2. Most people do not know how to compute a **weighted mean**, even when they understand the concept.
3. Due to the tons of biases that apply to human probabilistic reasoning, everyone gets *some* **probability** wrong.
  * Rare _independent_ events can occur twice in a row
  * Absolute risk ≠ Relative risk, and…
  * Relative risk ≠ Odds ratio
4. Most people naturally understand **growth rates**.
5. Most people naturally understand **exponential growth** (sometimes by confusing it with power laws).
  * Understanding of linear v. nonlinear relationships: squared, exponential, asymptotic (square root).
6. Almost everyone understands fractions, i.e. **ratios**, i.e. normalized measures.
  * Compare: GDP, GDP/capita, GDP/household/week/year
7. 95% of your readers will stick with **simple descriptives**—only the last 5% *might* look at the model.
8. Do not use **percentages** on small samples.
9. Do not use high levels of precision: **zero or one decimal** will fit most situations.
  * Units: natural, indices, fractions (percentages), quantiles.
10. **Sometimes, the answer is not in the data** (John Tukey, cited by Edward Tufte).

Remember that when building/plotting stuff.

Recommended:

* Nick J. Tierney, "[Getting your head around numbers and stats](http://www.njtierney.com/statistics/teaching/2013/11/01/statistics-for-journalists/)" (for basic stats)
* Edward R. Tufte (for all dataviz rules)

# Claims

* __Epistemic__: selected w/r/t rules of interpretation.
  * Fairness, transparency
  * Organised skepticism, __detachment__
  * Openness (universalism)
* __Technical__: selected w/r/t method of production.
   * Effectiveness (efficiency)
   * __Experience__ (local knowledge)
   * Expertise (sophistication)
* __Aesthetic__: selected w/r/t elegance.
   * "Authenticity"
   * __Introspective__, "resonates with inner stuff"
   * Fame
* __Normative__: selected w/r/t desirable goals.
   * _Sollen_: value-laden, moral
   * Justice, rightness
   * __Engagement__

Inspiration: [Patrick Thaddeus Jackson](http://kittenboo.com/blog/2015/10/15/finland-phd-presentation/)