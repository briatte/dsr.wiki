As a useR, you will at least hear about [Python](https://www.python.org/) from time to time, and _sometimes_ (not always) with good reason: there are things that are worth being done in Python rather than in R. Here is a list of resources to get you started. (It does not cover setting up your [Python environment](https://xkcd.com/1987/)).

For an overview of functions that achieve the same thing as the tidyverse ones, see this [conversion guide](https://github.com/pdwaggoner/python-to-tidy-R).

If you need a very short list of Python libraries to focus on, there you go:

- `pandas` for data wrangling
- `numpy` for all sorts of mathematical operations
- `matplotlib` and `seaborn` for plots
- `statsmodels` and `linearmodels` for statistical models
  - [`pyfixest`](https://github.com/py-econometrics/pyfixest) for fixed-effects estimation
  - see [py-econometrics](https://github.com/py-econometrics) for more
- `sklearn` for machine learning algorithms
  - [`scikit-plot`](https://github.com/reiinakano/scikit-plot) for plots of the above

Currently missing from the list below:

- An introduction to Web scraping with BeautifulSoup, lxml, requests etc.
- A clear separation between the free-to-read resources and the rest

## Handbooks

Ani Adhikari, John DeNero and David Wagner, _[Computational and Inferential Thinking: The Foundations of Data Science](https://inferentialthinking.com/)_, 2022

> Textbook for the [Data 8: Foundations of Data Science](http://data8.org/) course at UC Berkeley. Use both the course and the textbook as a starting point for 'Data 100' course (and textbook) mentioned below on this page.

Allen B. Downey, _[Elements of Data Science](https://allendowney.github.io/ElementsOfDataScience/README.html)_, 2022

> Quoting from the homepage: "an introduction to data science for people with no programming experience. My goal is to present a small, powerful subset of Python that allows you to do real work in data science as quickly as possible."

Allen B. Downey, [Think Stats. Exploratory Data Analysis in Python](https://greenteapress.com/wp/think-stats-2e/), 2014

> Free book. Almost ten years old, but still useful.

Dirk Hovy, _[Text Analysis in Python for Social Scientists. Prediction and Classification](https://www.cambridge.org/core/elements/abs/text-analysis-in-python-for-social-scientists/54B82AEA3FB586919A2265E6799ACB11)_, 2022

> A recent book that should help with the specific areas of text mining and text analysis with Python, although I am adding it to this list without having had a chance to take a proper look at its actual contents.

Matheus Facure Alves, _[Causal Inference for The Brave and True](https://matheusfacure.github.io/python-causality-handbook/landing-page.html)_, 2023

> A book that covers linear models, panel data, diff-in-diff, regression discontinuity designs, and more, all in Python. A good guide to using the relevant packages that allow to use these methods, i.e. `statsmodels` and `linearmodels`. Not a book for those who want to learn Python, despite the fact that it contains lots of useful code to learn e.g. plots with `matplotlib` and `seaborn`.

Jacqueline Kazil and Katharine Jarmul, _[Data Wrangling with Python](https://www.oreilly.com/library/view/data-wrangling-with/9781491948804/)_, 2016

> A book that covers data import, data wrangling, and Web scraping using the `Scrapy` library, as well as APIs. The list of appendices looks very useful.

Sam Lau, Joey Gonzalez, and Deb Nolan, _[Learning Data Science](https://learningds.org/intro.html)_, f. 2023

> Forthcoming book based on the [Principles and Techniques of Data Science](https://ds100.org/) ('Data 100') course at UC Berkeley. Assumes you know Python already, which you will, if you take the course, and before you do, also take the 'Data 8' course mentioned above.

Andreas C. Müller, Sarah Guido, _[Introduction to Machine Learning with Python](https://www.oreilly.com/library/view/introduction-to-machine/9781449369880/)_, 2016

> All the essentials, in just one book.

Sebastian Raschka and Vahid Mirjalili, _[Python Machine Learning](https://github.com/rasbt/python-machine-learning-book-3rd-edition)_, 2019

> Extensive book. The first author also has a full course for you: [Machine Learning](https://github.com/rasbt/stat479-machine-learning-fs18) (University Wisconsin-Madison, 2018).

Arthur Turrell _et al._, _[Python for Data Science](https://aeturrell.github.io/python4DS/welcome.html)_, 2022

> A Python equivalent of the same book for R. Free to read online, and like its R equivalent, pretty extensive.

Jake VanderPlas, _[Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/)_, 2016

> This book covers essential Python data science modules: NumPy, Pandas, Matplotlib, and machine learning with Scikit-learn. The only other module that you will actually need is [statsmodels](https://www.statsmodels.org/).

## Tutorials

Tim Hopper, [Python Plotting for Exploratory Data Analysis](https://pythonplot.com/), 2020

> Basic plots, using `matplotlib` or other libraries built on top of it.

Rafe Kettler, [A Guide to Python's Magic Methods](https://rszalski.github.io/magicmethods/), 2012

> Python has this `__thing__` called magic methods. Check out how they work.

Lev Maximov, [Pandas Illustrated: The Definitive Visual Guide to Pandas](https://betterprogramming.pub/pandas-illustrated-the-definitive-visual-guide-to-pandas-c31fa921a43)

> Data wrangling with the Pandas package. If you are coming from R, see also Conor MM's [R to Python [pandas] useful data wrangling snippets](https://gist.github.com/briatte/ad24bb323d2603dbdd3af35086147c83).

Ines Montani, [Advanced NLP with spaCy](https://course.spacy.io/) (n.d.)

> A full course on text mining and natural language processing with one of the best Python libraries around.

Guillaume Plique _et al._, [minet: Web Mining Library and Command Line Tool Written in Python](https://medialab.sciencespo.fr/en/tools/minet/)

> A tool made by the médialab at Sciences Po, Paris. Check the [Github repository](https://github.com/medialab/minet) for the full documentation.

Jake VanderPlas, _[A Whirlwind Tour of Python](https://jakevdp.github.io/WhirlwindTourOfPython/)_, 2016

> This tutorial will show the Python language essentials. It is intended at people familiar with another language.

## Courses

Tomas Beuzen, [Python Programming for Data Science](https://www.tomasbeuzen.com/python-programming-for-data-science/README.html), 2021

> The basics of Python and Pandas, with a few more things on NumPy.

DataCamp, [Python Data Science Track](https://github.com/AmoDinho/datacamp-python-data-science-track), n.d.

> All slides and code from a popular online learning platform.

Ethan Swan and Bradley Boehmke, [Intro to Python for Data Science Workshop](https://github.com/uc-python/intro-python-datasci), c. 2022

> Very easy to follow. View it [as Binder notebooks](https://mybinder.org/v2/gh/uc-python/intro-python-datasci/master?urlpath=lab), or follow [the slides](https://uc-python.github.io/intro-python-datasci/).

Stefan McCabe, [Programming with Data](https://sdmccabe.github.io/ds2001/)

> Harder to follow, but lists many interesting examples for replication.

Thomas J. Sargent and John Stachurski, [Quantitative Economics with Python](https://quantecon.org/lectures/index.html)

> Three courses for ~~the price of one~~ free.

### Courses in French

- ~~Kim Antunez~~ Lino Galiana, [Python pour la data science](https://pythonds.linogaliana.fr/), 2023
- Ewen Gallic, [Python pour les économistes](http://egallic.fr/Enseignement/Python/propos-liminaires.html), 2018

### Courses with certificates

The following list was sent by a student (thanks Urjasvi) who was looking for Python courses from providers that deliver completion certificates:

- Coursera: Charles Russell Severance, [Python for Everybody Specialization](https://www.coursera.org/specializations/python)
- Coursera: Paul Resnick and Steve Oney, [Python Basics](https://www.coursera.org/learn/python-basics)

More might be available via e.g. DataCamp and edX.

---

_Based on [a few bookmarks](https://pinboard.in/u:phnk/t:python/) dating back to 2017-03-15 (I did not dig into the older ones)._