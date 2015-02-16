** Background

[[https://github.com/ropensci/plotly][plotly]] is the official R package for interfacing with the [[https://plot.ly/][plot.ly]] interactive plotting web app. It has been part of the ROpenSci project since 2014. The goal of this GSOC project is to implement more features for the ggplotly function, which uploads a ggplot to Plotly. Implementing a more complete ggplotly function is important for useRs who want to share their data and plots on the web using Plotly.

** Related work

The [[https://github.com/hadley/ggplot2][ggplot2]] package implements ggplots, which are the input data for the ggplotly function.

Many other R packages are available for data visualization on the web, and some are discussed on [[http://cran.r-project.org/web/views/WebTechnologies.html][the CRAN Web Technologies task view]].

** Ideas for GSOC 2015 coding projects

An ideal student project will implement several improvements to
the ggplotly functionality of the plotly package. 
- [[https://github.com/hadley/ggplot2][Open issues]] include bugs to fix and new features to implement.
- One goal of ggplotly is to support all plots shown in the [[http://www.cookbook-r.com/Graphs/][Graphs section of the R cookbook]].
- Another goal is to support all plots shown on the [[http://docs.ggplot2.org/current/][ggplot2 documentation web site]].

** Mentors

Please get in touch with [[https://github.com/chriddyp][Chris Parmer]] <chris@plot.ly> and
[[https://github.com/mkcor][Marianne Corvellac]] <marianne@plot.ly> as soon as possible to discuss a more precise coding project plan.

** Tests

Do one or several --- doing more tests makes you more likely to
be selected.
- Easy: use the =ggplotly= function of the plotly package to upload a ggplot of your own design to Plotly. Post a link here to the original ggplot (saved using the =png= graphics device in R) and the plotly version.
- Medium: To demonstrate knowledge of the Plotly API, manually construct a plotly JSON list in R (for the same data set that you used for the Easy test), and upload that to Plotly.
```r
py <- plotly("USER", "PASS")
py$plotly(my.json.list)
```
- Hard: using the same data set, write a testthat unit test for the salient features of your plot.
