The Kretschmann configuration consists of a thin metal film, typically 50nm of gold or silver, deposited on top of a high-index prism (n=1.5 for glass). Light incident from the prism side undergoes total internal reflection (TIR) above ~45 degrees (internal angle). The evanescent field associated with TIR penetrates the metal and may couple to surface plasmon-polaritons supported at the air/metal interface.

Here we model the optical properties of such a system, starting with the angular variation of the reflectivity.

### Reflectivity against internal incident angle for the Kretschmann configuration, at fixed wavelength




#### Setting up


```r
library(planar)
library(ggplot2)
require(reshape2)
require(plyr)

wvl <- 632.8
gold <- epsAu(wvl)
```


#### Modelling the reflectivity


```r
results <- recursive_fresnelcpp(epsilon = list(1.5^2, gold$epsilon, 1), lambda = gold$wavelength, 
    thickness = c(0, 50, 0), theta = seq(0, pi/2, length = 2000), polarisation = "p")
str(results)
```

```
## List of 7
##  $ k0          : num 0.00993
##  $ theta       : num [1:2000] 0 0.000786 0.001572 0.002357 0.003143 ...
##  $ q           : num [1:2000] 0 0.000786 0.001572 0.002357 0.003143 ...
##  $ reflection  : cplx [1:2000] 0.599+0.709i 0.599+0.709i 0.599+0.709i ...
##  $ transmission: cplx [1:2000] 0.142-0.122i 0.142-0.122i 0.142-0.122i ...
##  $ R           : num [1:2000] 0.861 0.861 0.861 0.861 0.861 ...
##  $ T           : num [1:2000] 0.0349 0.0349 0.0349 0.0349 0.0349 ...
```


#### Plotting the results


```r
m <- melt(data.frame(results), id = "theta", meas = c("R"))

tir <- asin(1/1.5) * 180/pi

ggplot(m) + geom_vline(aes(xintercept = x), data = data.frame(x = tir), linetype = 2, 
    color = "grey50") + geom_path(aes(theta * 180/pi, value, color = variable)) + 
    labs(colour = "material") + scale_color_brewer(palette = "Set1") + scale_y_continuous("Reflectivity", 
    expand = c(0, 0), limits = c(0, 1)) + scale_x_continuous("Internal angle /degrees", 
    expand = c(0, 0), breaks = seq(0, 90, by = 15))
```

![plot of chunk reflectivity](kretschmann/reflectivity.png) 


#### Position of the reflectivity minimum


```r
ddply(m, .(variable), summarize, spp = theta[which.min(value)] * 180/pi)
```

```
##   variable   spp
## 1        R 44.44
```

