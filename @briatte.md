- [Strong views](#strong-views)
- [Principles](#principles)
- [References](#references)
- [Axioms](#axioms)
- [Claims](#claims)

# Strong views

I will die on those hills

1. Report as few precision digits as necessary.

    Most of the time, [that's one](https://web.archive.org/web/20150912014852/http://politics.as.nyu.edu/docs/IO/2576/sj_driver.pdf). There are [receivable counter-views](http://www.boydetective.net/wp-content/uploads/2015/05/Freese_SocSci_2014.pdf).

    Nathaniel Beck never published his paper in support of his `leanout` Stata package, but everything in there was correct and warranted. The `leanout` package strips regression results to their bare bones: 1-digit estimates, _N_, and RMSE. Damn right.

2. RMSE is useful. R-squared is not.

    And RMSE should be renamed ‘penalized average error’ for clarity.

3. Anything that looks like stepwise regression is [a bad idea](https://www.stata.com/support/faqs/statistics/stepwise-regression-problems/).

    It's not anyone's fault regularization came much later.

# Principles

- __No synthetic data, no toy data__ ([e.g. Iris](http://notstatschat.tumblr.com/post/155194690691/the-iris-data)).
  - 100% real-world data.
  - Try to study _just one_ dimension (counts, timelines).
  - Try to study _too many_ dimensions (text, surveys).
- __Write code for humans, write data for computers__ ([Vince Buffalo](https://twitter.com/vsbuffalo/statuses/358699162679787521)).
  - Literate programming, style guidelines.
  - _[Clean Code](https://www.pearsonhighered.com/program/Martin-Clean-Code-A-Handbook-of-Agile-Software-Craftsmanship/PGM63937.html)_ concepts ([e.g. JavaScript](https://github.com/ryanmcdermott/clean-code-javascript)).
  - Machine-readable data formats.

# References

Not listed in the syllabus:

- Hardin, J. _et al._ 2015. [Data Science in Statistics Curricula: Preparing Students to `Think with Data’.](http://www.tandfonline.com/doi/full/10.1080/00031305.2015.1077729) _The American Statistician_.
- Imai, K. 2015. [How to Teach Quantitative Methods to Social Science Students: The Princeton Experience.](http://imai.princeton.edu/talk/files/Q-Step15.pdf) Q-Step Programme Symposium, Warwick.
- Schindler, M. 2014. [In Defense of Imprecision: Why Traditional Approaches to Data Visualization are Changing.](http://www.slideshare.net/freshdatabos/14-1105-markschindlerdatavizbostondatafest) Boston Data Festival.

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

* Nick J. Tierney, "[Getting your head around numbers and stats](http://www.njtierney.com/statistics/teaching/2013/11/01/statistics-for-journalists/)" (for basic stats) ([new link](https://www.njtierney.com/post/2013/11/01/stats-for-journo/), assigned to Session 1)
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