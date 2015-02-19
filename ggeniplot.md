## Make on-the-fly visualizations of genealogical data

**Summary:** Re-factor the [phyViz package](http://dicook.github.io/phyViz) into a new package named ggeniplot with new methods to render ancestors and descendants of a given line or variety.

**Description:** : Interactively draw genealogy trees from database of known lineage. Select number of ancestors and descendants to show. Show shortest path between two lines, and superimpose over full lineage. Organize nodes horizontally by time of emergence, and vertically by a given additional variable.

```r
> library(devtools)
> install_github("phyViz", "dicook")
```

**Related work:** 

**Potential tasks:** 
  * Order nodes by time of appearance of line/variety, or by a given variable
  * 
  * 

**Skills required:** 

Knowledge of genealogical data structures, igraph, ggplot2, shiny

**Test:** Fork the package on [GH](https://github.com/Rapporter/pander) and create a pull-request implementing a method for `tables::tabular`. Quick and dirty solution:

```r
> 
```

**Mentor:** [Di Cook](https://github.com/dicook) ([@](mailto:visnut {at} gmail {dot} com)) and [Susan Vanderplas](https://github.com/srvanderplas) ([@](mailto:srvanderplas {at} gmail {dot} com)) as backup mentor

**Disclaimer:** 
