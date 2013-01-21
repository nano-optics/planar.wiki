The Kretschmann configuration consists of a thin metal film, typically 50nm of gold or silver, deposited on top of a high-index prism (n=1.5 for glass). Light incident from the prism side undergoes total internal reflection (TIR) above ~45 degrees (internal angle). The evanescent field associated with TIR penetrates the metal and may couple to surface plasmon-polaritons supported at the air/metal interface.

Here we model the optical properties of such a system, starting with the angular variation of the reflectivity.

### Reflectivity against internal incident angle for the Kretschmann configuration, at fixed wavelength




#### Setting up


```r
library(planar)
library(ggplot2)
require(reshape2)
library(gridExtra)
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
m <- data.frame(results[c("theta", "R")])

tir <- asin(1/1.5) * 180/pi

ggplot(m) + geom_vline(aes(xintercept = x), data = data.frame(x = tir), linetype = 2, 
    color = "grey50") + geom_line(aes(theta * 180/pi, R)) + scale_y_continuous("Reflectivity", 
    expand = c(0, 0), limits = c(0, 1)) + scale_x_continuous("Internal angle /degrees", 
    expand = c(0, 0), breaks = seq(0, 90, by = 15))
```

![plot of chunk reflectivity](kretschmann/reflectivity.png) 


#### Variation of the parameters, and effect on the resonance

We now look at the effect of changing the refractive index of the surrounding medium. First, we wrap the calculation in a function, and loop over this function with a vector of refractive indices.


```r

simulation <- function(thickness = 50) {
    results <- recursive_fresnelcpp(epsilon = list(1.5^2, gold$epsilon, 1^2), 
        lambda = gold$wavelength, thickness = c(0, thickness, 0), theta = seq(0, 
            pi/2, length = 2000), polarisation = "p")
    data.frame(results[c("theta", "R")])
    
}

## loop over parameters
parameters <- function(res = 10) data.frame(thickness = seq(0, 100, length = res))

d1 <- mdply(parameters(10), simulation)
d2 <- mdply(parameters(300), simulation)


p1 <- ggplot(d1) + geom_line(aes(theta * 180/pi, R, colour = thickness, group = thickness)) + 
    scale_y_continuous("Reflectivity", expand = c(0, 0), limits = c(0, 1)) + 
    scale_x_continuous("Internal angle /degrees", expand = c(0, 0), breaks = seq(0, 
        90, by = 15)) + guides(colour = guide_legend())

## colour map
p2 <- ggplot(subset(d2, theta < 70 * pi/180)) + geom_raster(aes(theta * 180/pi, 
    thickness, fill = R)) + scale_y_continuous("thickness", expand = c(0, 0)) + 
    scale_x_continuous("Internal angle /degrees", expand = c(0, 0), breaks = seq(0, 
        90, by = 15))

grid.arrange(p1, p2, nrow = 1)
```

![plot of chunk loop](kretschmann/loop.png) 




```r
minimum <- ddply(d2, .(thickness), summarize, angle = theta[which.min(R)] * 
    180/pi, min = min(R))
ggplot(melt(minimum, id = "thickness")) + facet_grid(variable ~ ., scales = "free") + 
    geom_line(aes(thickness, value))
```

![plot of chunk variation](kretschmann/variation.png) 

