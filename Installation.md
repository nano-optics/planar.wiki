## Installing R

R is open-source, and available for all major platforms. See this [documentation for detailed instructions](http://cran.r-project.org/doc/manuals/R-admin.html), or simply [download and install it](http://www.r-project.org/index.html).

_Optionally_, I would suggest you also install a good script editor, such as [Rstudio](http://rstudio.org/), or emacs (with ESS mode).

## Installing the planar package and its dependencies

The easiest way to install packages is from within R itself; it will download the files from the [central repository](http://cran.r-project.org/index.html) and install the packages in a local library.

### Quick way

```
install.packages("planar", dependencies = TRUE)
```

### Alternative: step-by-step way: pre-installing required and suggested dependencies manually
```
required <- c("Rcpp", # R/C++ interface
              "RcppArmadillo", # Rcpp interface with the Armadillo linear algebra C++ library
              "statmod", # provides Gauss-Legendre quadrature points for orientation-averaging
              "randtoolbox", # helping functions for Quasi-Monte Carlo integration
              "reshape2", # data reshaping
              "cubature"
              )
suggested <- c("dielectric", # permittivity of common materials
               "lattice", # level and contour plots
               "ggplot2", # plotting and data reshaping
               "gridExtra", # misc. plotting facilities
               "Hmisc", # misc. utilities (rename factors)
               "plyr" # convenience split-and-apply functions
               )
dependencies <- c(required, suggested)
install.packages(dependencies)
install.packages("planar")
```

## Loading the package

```
library(planar)
?"planar-package" # access to help
```

## First steps
```
## Introductory document
vignette(package = "planar")

## A few examples
demo(package = "planar")
```

## Basic example

[Simulating extinction and optical activity from a dimer of gold nanorods](basic)

## Demos included in the package

[clusters_3d](clusters_3d) generate 3D views of some predefined cluster shapes using RGL rendering or povray

[dimer_linear](dimer_linear) extinction spectrum of a dimer of gold nanorods

[dimer_cd](dimer_cd) circular dichroism for a chiral dimer of gold nanorods

[helix_cd](helix_cd) circular dichroism for a helix of gold nanoparticles

[diffractive_chain](diffractive_chain) extinction spectrum of a square array of gold nanorods

[lattice_sum](lattice_sum) lattice sum for a 2D square array of dipoles

[timing_dispersion](timing_dispersion) testing the direct inversion of the interaction matrix vs solving the linear system