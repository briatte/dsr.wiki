All readings, videos and recommended resources, as a single page. Those are sent, with comments, through course emails.

- [ ] Move some of the `README` recap notes to here.
- [ ] Complete; see [[Readings]].

## Week 1 (Software)

### Handbooks

- Ismay and Kim, ch. 1 ([‘Getting Started’][moderndive-1])

[moderndive-1]: https://moderndive.com/1-getting-started.html

### Optional

- McCullough and Yalta, [“Spreadsheets in the Cloud – Not Ready Yet”][mccullough-yalta13], _Journal of Statistical Software_, 2013

  This article explains one of the reasons why we are using statistical software for this course, and not a spreadsheet editor. It's not just because that spreadsheets are error-prone, that their workflows are mostly irreproducible, and that they have caused a huge amount of mistakes in the past: it's also because they are not computationally accurate.

[mccullough-yalta13]: https://doi.org/10.18637/jss.v052.i07

- McNamara, [“Key Attributes of a Modern Statistical Computing Tool”][mcnamara19], _The American Statistician_, 2019

  This article shows you what qualities are gradually being built into statistical software like R. Note the importance of the learning curve for beginners, and the importance of visualization. The article is available as a [preprint][mcnamara19-preprint] if you need to bypass the paywall.

[mcnamara19]: https://doi.org/10.1080/00031305.2018.1482784
[mcnamara19-preprint]: https://arxiv.org/abs/1610.00985

## Week 2 (Workflows)

### Optional

- StackOverflow (and CrossValidated)
- (???) Cheatsheets

## Week 3 (Data)

- Mostly `{tidyverse}`.

## Handbooks

- Ismay and Kim, ch. 3 ([‘Data Wrangling’][moderndive-3])

[moderndive-3]: https://moderndive.com/3-wrangling.html

## Optional

- Briatte, _[Quantitative Social Science Data](https://f.briatte.org/teaching/quanti/data)_, 2023

  A Web page that lists many social science datasets.

- Broman and Woo, [“Data Organization in Spreadsheets”][broman-woo18], _The American Statistician_, 2018

  While spreadsheet editors are not suitable for data science (see the McCullough and Yalta 2013 reading from Session 1), organising data within spreadsheets is a different topic. This article covers the basics of how to do so in order for the result to be machine-readable (i.e. understandable by a computer for import). The text is also [available outside of the paywall][broman-woo18-online].

[broman-woo18]: https:://doi.org/10.1080/00031305.2017.1375989
[broman-woo18-online]: https://kbroman.org/dataorg/

- Elff, _[Data Management in R](https://www.elff.eu/book/data-management-r/)_, 2020

  A full book on the topic of data wrangling, with many ‘notebooks’ to illustrate how it works. Cited in the slides.

- Ellis and Leek, [“How to Share Data for Collaboration”][ellis-leek17], _PeerJ Preprints_, 2017.

  Open-access. Like the Broman and Woo 2018 reading above, part of a series of [preprints on data science][peerj-ds].

[ellis-leek17]: https://doi.org/10.7287/peerj.preprints.3139v5
[peerj-ds]: https://peerj.com/collections/50-practicaldatascistats

- Wickham, [“Tidy Data”][wickham14], _Journal of Statistical Software_, 2014

[wickham14]: https://vita.had.co.nz/papers/tidy-data.html

## Week 4 (Visualization)

- Mostly `{ggplot2}`.

### Handbooks

- Ismay and Kim, ch. 2 ([‘Data Visualization’][moderndive-2])

[moderndive-2]: https://moderndive.com/2-viz.html

### Optional

- Chang, _R Graphics Cookbook_

- Wickham, [“A Layered Grammar of Graphics”][wickham10], _Journal of Computational and Graphical Statistics_, 2010

[wickham10]: https://vita.had.co.nz/papers/layered-grammar.html

## Week 5 (Description)

### Handbooks

- Ismay and Kim, Appendix A ([‘Statistical Background’][moderndive-a]) and B ([‘Inference Examples’][moderndive-b])

  Glossary and illustrated concepts.

[moderndive-a]: https://moderndive.com/A-appendixA.html
[moderndive-b]: https://moderndive.com/B-appendixB.html

### Optional

- (???) Ismay and Kim, ch. 7 ([‘Sampling’][moderndive-7]) and 8 ([‘Bootstrapping and confidence intervals’][moderndive-8])

  Goes deeper into the core topics of the session.

[moderndive-7]: https://moderndive.com/7-sampling.html
[moderndive-8]: https://moderndive.com/8-confidence-intervals.html

## Week 6 (Association)

### Handbooks

- Ismay and Kim, ch. 9 ([‘Hypothesis testing’][moderndive-9])

[moderndive-9]: https://moderndive.com/9-hypothesis-testing.html

## Week 7 (Correlation)

- Quick coverage of linear correlation
- Intuitive exploration of simple linear _regression_

### Handbooks

- (???) Ismay and Kim, ch. 5 ([‘Basic regression’][moderndive-5])

  Anticipates on next week.

[moderndive-5]: https://moderndive.com/5-regression.html

## Week 8 (Regression)

- Model manipulation with `{broom}`

### Handbooks

- (???) Ismay and Kim, ch. 6 ([‘Multiple regression’][moderndive-6]) and 10 ([‘Inference for regression’][moderndive-10])

[moderndive-6]: https://moderndive.com/6-multiple-regression.html
[moderndive-10]: https://moderndive.com/10-inference-for-regression.html

### Videos

- Bail/SICSS, ~~[Linear models](https://youtu.be/Ql_vfdAec2Y)~~ (not very convincing)
- Matthijs Rooduijn _et al._, Intermediate Statistics, Module 3 ([‘Simple regression’](https://www.youtube.com/playlist?list=PLyLpEs0x9BnmZFXpKpWgEUMmu1Fv-n_O9))
- Matthijs Rooduijn _et al._, Intermediate Statistics, Module 4 ([‘Multiple regression’](https://www.youtube.com/playlist?list=PLyLpEs0x9BnnDik99xLBH1yxkUCL4E7jk))
- Visually Explained, [Linear Regression in 2 minutes](https://www.youtube.com/watch?v=CtsRRUddV2s)

### Optional

- Kam and Franzese, _[Modeling and Interpreting Interactive Hypotheses in Regression Analysis][kam-franzese07]_, University of Michigan Press, 2007, ch. 2 (‘Interactions in social science’) and 3 (‘Theory to practice’)

[kam-franzese07]: https://www.press.umich.edu//206920

- Sanchez and Marzban, _All Models are Wrong_, ch. 5 ([‘Linear regression’](https://allmodelsarewrong.github.io/ols.html))

  This reading clearly shows what the intuition behind linear regression is, and also gives you its mathematical foundations in matrix algebra and a few equations. Skip those if you find them too challenging, and focus on the geometrical insights, which are perfectly understandable on their own.

- Schrodt, [“Seven Deadly Sins of Contemporary Quantitative Political Analysis”][schrodt10], APSA 2010 Annual Meeting

  Some hard truths about how (mostly linear) regression is misused in our academic discipline. Any scientific method that gets used a lot will suffer from overuse. This paper is a detailed critique of how that happens every day in political science, and in other fields too.

[schrodt10]: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1661045

- Shalizi, _[The Truth About Linear Regression](https://www.stat.cmu.edu/~cshalizi/TALR/)_, 2019

  Free to read online. Delivers exactly what it says on the tin: the truth about linear regression, in 406 detailed pages. A much longer version of the Sanchez and Marzban reading above, one might say, with much harder mathematical parts. Check chapter 13 on regression diagnostics in particular.

- Wickham _et al._, [“Visualizing Statistical Models”][wickham15], _Statistical Analysis and Data Mining_, 2015

[wickham15]: https://vita.had.co.nz/papers/model-vis.html
[wickham15-doi]: https://doi.org/10.1002/sam.11271

## Week 9 (nonlinearity)

### Handbooks
### Videos
### Optional

- Sanchez and Marzban, _All Models are Wrong_, ch. 9 ([‘Logistic regression’](https://allmodelsarewrong.github.io/logistic.html))

  For the more mathematically minded.

## Week 10

### Handbooks
### Videos

- [x] Open University, [Opinion polls in a nutshell](https://www.youtube.com/playlist?list=PLhQpDGfX5e7DKIcSVHcrk3R3YuH7dmtxo), 2015
- [x] Pew Research Center, [Survey Basics](https://www.pewresearch.org/topic/methodological-research/survey-basics/), 2018-2019
  - [Can we still trust polls?](https://www.pewresearch.org/fact-tank/2018/05/14/can-we-still-trust-polls/)
  - [Methods 101: How is polling done around the world?](https://www.pewresearch.org/methods/2019/07/16/video-how-is-polling-done-around-the-world/)
  - [Methods 101: Random Sampling](https://www.pewresearch.org/methods/2017/05/12/methods-101-video-random-sampling/)
  - [Methods 101: What are nonprobability surveys?](https://www.pewresearch.org/methods/2018/08/06/video-explainer-what-are-nonprobability-surveys/)
  - [Methods 101: Survey Question Wording](https://www.pewresearch.org/methods/2018/03/21/methods-101-video-question-wording/)
  - [Phone vs. online surveys: Why do respondents’ answers sometimes differ by mode?](https://www.pewresearch.org/methods/2019/02/07/methods-101-mode-effects/)

### Optional

- Damico, [“Transitioning to R: Replicating SAS, Stata, and SUDAAN Analysis Techniques in Health Policy Data”][damico09], _R Journal_, 2009

  A detailed look at how to handle survey weights in different statistical software, with a focus on obtaining identical results in R and in other software packages. Free to read online.

[damico09]: https://journal.r-project.org/archive/2009/RJ-2009-018/index.html
[damico09-doi]: https://doi.org/10.32614/RJ-2009-018

- Gelman, [“Struggles with Survey Weighting and Regression Modeling”][gelman07], _Statistical Science_, 2007

  The first sentence of the article says it all: survey weighting is a mess, and it is hard to correctly use survey weights in any statistical software. The article explains why, and why it is still important to use them.

[gelman07]: https://www.stat.columbia.edu/~gelman/research/published/STS226.pdf
[gelman07-doi]: https://doi.org/10.1214/088342306000000691

- McNamara and Horton, [“Wrangling Categorical Data in R”][mcnamara-horton18], _The American Statistician_, 2018

  A lot of survey data come as categorical data. Handling that kind of data in R requires an understanding of factors. This paper covers the basics, using both base R and the `{forcats}` package, which offers a set of helpful functions to deal with that data type. The text is [available as a preprint][mcnamara-horton18-preprint].

[mcnamara-horton18]: https://doi.org/10.1080/00031305.2017.1356375
[mcnamara-horton18-preprint]: https://arxiv.org/abs/1610.00985

## Week 11 (Classification)

- PCA/MCA: `explor` (mentioned in slides, not used in class)

### Handbooks

TODO: separate into core and optional.

- (???) [Zumel and Mount 2019][zumel-mount19], ch. 9 (cited for data)
- James et al., _[An Introduction to Statistical Learning][isl]_, ch. 10

  For the more mathematically minded.

- Sanchez and Marzban, _All Models are Wrong_, ch. [4][amaw4], [24][amaw24], [30][amaw30], [31][amaw31] and [32][amaw32]

  Also for the more mathematically minded.

- Waggoner, (LINK REQUIRED) _[Modern Dimension Reduction][mdr-book]_, ch. 2 ([free preprint][mdr-preprint]) ([full code and data][mdr-github])
- Waggoner, (TITLE MISSING) _[Unsupervised…][waggoner20]_, ch. 2—4 in particular

[zumel-mount19]: https://www.manning.com/books/practical-data-science-with-r-second-edition
[amaw4]: https://allmodelsarewrong.github.io/pca.html
[amaw30]: https://allmodelsarewrong.github.io/clustering.html
[amaw24]: https://allmodelsarewrong.github.io/classif.html
[amaw31]: https://allmodelsarewrong.github.io/kmeans.html
[amaw32]: https://allmodelsarewrong.github.io/hclus.html
[isl]: https://www.springer.com/de/book/9781461471370
[mdr-book]: /
[mdr-preprint]: https://arxiv.org/abs/2103.06885
[mdr-github]: https://github.com/pdwaggoner/dimension-reduction-CUP/
[waggoner20]: https://www.cambridge.org/core/elements/unsupervised-machine-learning-for-clustering-in-political-and-social-research/BF62D1E8F6DB3237D5CE524FBFCBA33A

### Videos

- [x] Pew Research Center, [Methods 101: What is machine learning, and how does it work?](https://www.pewresearch.org/methods/2020/06/04/video-what-is-machine-learning-and-how-does-it-work/), 2020
- [x] Josh Starmer, [StatQuest videos on PCA et al.](https://www.youtube.com/c/joshstarmer/search?query=pca)
- [x] [Visually Explained](https://www.youtube.com/@VisuallyExplained/videos)
  - [Principal Component Analysis (PCA)](https://www.youtube.com/watch?v=FD4DeN81ODY) (in 6 minutes)
  - [Support Vector Machine (SVM) in 2 minutes](https://www.youtube.com/watch?v=_YPScrckx28)
- [x] Silge, [Dimensionality reduction of UN voting patterns](https://youtu.be/ZByO3D7faPs) ([blog post](https://juliasilge.com/blog/un-voting/))

### Optional

- Breiman, [“Statistical Modeling: The Two Cultures”][breiman01], _Statistical Science_, 2001

[breiman01]: https://doi.org/10.1214/ss/1009213726

- Matthew Conlen and Fred Hohman, [The Beginner's Guide to Dimensionality Reduction](https://dimensionality-reduction-293e465c2a3443e8941b016d.vercel.app/), 2018

  Online guide, cited in the slides.

## Week 12

- maps: `sf`, `sfdep` (mentioned in slides, not used in class)
- text: `tidytext`
- text,  mentioned in slides, not used in class: `quanteda`, `topicmodels`, `stm`
- extra stuff, e.g. Git/GitHub, R Markdown, Quarto

### Handbooks

On maps:

- Edzer Pebesma and Roger Bivand, _[Spatial Data Science](https://r-spatial.org/book/)_, 2022
- Robin Lovelace _et al._, _[Geocomputation with R](https://r.geocompx.org/)_, 2022
- Yeh Chia Jung, _[Spatial Analysis with R](https://chiajung-yeh.github.io/Spatial-Analysis/)_, 2023

On text:

- Joe Ornstein, _[Text as Data](https://joeornstein.github.io/text-as-data/)_ (course/book companion)
- Julia Silge and David Robinson, _[Tidy Text Mining](https://www.tidytextmining.com/)_, 2022
- Emil Hvitfeldt and Julia Silge, _[Supervised Machine Learning for Text Analysis in R](https://smltar.com/)_, 2022

### Videos

- [x] SCISS 2020, text analysis (Week 12)
  - An Introduction to Text Analysis: https://youtu.be/pLsC4UyzX_U
  - Text Analysis Basics: https://youtu.be/TAlO-5NJB7I
  - Dictionary-Based Text Analysis (TF-IDF): https://youtu.be/wSIi2ZRKjaE
  - Text Networks: https://youtu.be/-2dBI2ULcQw
  - Topic Models: https://youtu.be/IUAHUEy1V0Q
- [ ] Robinson
- [ ] Silge

Also mentioned in the slides, Savage on Bourdieu: https://www.youtube.com/watch?t=2229&v=EsUy3wV7O5A

### Optional

- CRAN Task Views
- Jennifer Bryan _et al._, _[Happy Git with R](https://happygitwithr.com/)_, n.d.
- RStudio/Posit, [R Markdown](https://rmarkdown.rstudio.com/)
- RStudio/Posit, [Quarto](https://quarto.org/)