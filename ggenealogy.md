## Generate on-the-fly visualizations of genealogical data

**Summary:**

Re-factor the [phyViz package](http://dicook.github.io/phyViz) into a new package called **ggenealogy**.

Genealogists wish to study the parent-child relationship between groups of organisms. Visual representations of genealogical relationships allow scientists to more effectively understand the historical changes that caused novel and desirable traits to arise in lineages. For example, in crops, desirable modifications could include an increase in protein yield or an increase in disease resistance. However, there are also times when lineages of detrimental traits can be viewed, such as to determine the origin of hazardous traits in rapidly-evolving viruses.

While there are visual methods available for genealogical data structures, there is a need for additional development of tools that are more customized to particular needs that arise when scientists want to make informed decisions while visualizing their data.

**Description:** 

  * Draw interactive genealogy trees from database of known lineage.
  * Select generation number of ancestors and descendants to show around a given variety.
  * Show shortest path between two given varieties, and superimpose over full lineage structure.
  * Obtain graph theory measures of the full lineage structure.
  * Produce color matrix plots of variables between a subset of varieties.

```r
> library(devtools)
> install_github("phyViz", "dicook")
```

**Related work:** 

  * [pedigree](http://cran.r-project.org/web/packages/pedigree/index.html)
  * [pedigreemm](http://cran.r-project.org/web/packages/pedigreemm/index.html)
  * [kinship2](http://cran.r-project.org/web/packages/kinship2/index.html)

**Potential tasks:** 

  * Incorporate Shiny to allow users to examine genealogy visualization tools in a more interactive way
  * Organize nodes horizontally by time of emergence, and vertically by a given additional variable.
  * Test the package on multiple toy datasets
    * Soybean parent-child relationships
    * Barley parent-child relationships
    * Mathematics Genealogy Project (http://genealogy.math.ndsu.nodak.edu/)
  * Enhance the flexibility of potential data input types
    * Currently-required input format is a data frame of parent-child relationships
    * Possible input types include Purdy Notation System
  * Test and adapt the plotting tools so that they can be used for both exploratory data analysis and publication purposes.
  * Integrate ggenealogy functions with ggplot2 and ggbio packages

**Skills required:** 

Knowledge of genealogical data structures, [igraph](http://cran.r-project.org/web/packages/igraph/index.html), [ggplot2](http://cran.r-project.org/web/packages/ggplot2/index.html), [shiny](http://cran.r-project.org/web/packages/shiny/index.html), and [devtools](http://cran.r-project.org/web/packages/devtools/index.html).

**Test:**

Install the phyViz package. Test it out by reporting the number of steps between the soybean lines Clark and Calland.

**Mentor:**

[Di Cook](https://github.com/dicook) ([@](mailto:visnut {at} gmail {dot} com)), [Michelle Graham](mailto:magraham {at} iastate {dot} edu) and [Susan Vanderplas](https://github.com/srvanderplas) ([@](mailto:srvanderplas {at} gmail {dot} com)) as backup mentor

**Reference:** 

  * A [student paper competition](http://stat-computing.org/awards/student/) piece written about the [phyViz package](https://github.com/lrutter/PhyVizPaper/blob/master/phyViz.pdf).