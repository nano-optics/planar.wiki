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
silver <- epsAg(wvl)
gold <- epsAu(wvl)
```


#### Modelling the reflectivity


```r
parametersAu <- list(epsilon = list(1.5^2, gold$epsilon, 1), lambda = gold$wavelength * 
    1000, thickness = c(0, 50, 0), theta = seq(0, pi/2, length = 2000), polarisation = "p")

parametersAg <- list(epsilon = list(1.5^2, silver$epsilon, 1), lambda = silver$wavelength * 
    1000, thickness = c(0, 50, 0), theta = seq(0, pi/2, length = 2000), polarisation = "p")

dAu <- do.call(recursive.fresnel2, parametersAu)
dAg <- do.call(recursive.fresnel2, parametersAg)
```


#### Plotting the results


```r
m <- melt(data.frame(angle = parametersAu$theta * 180/pi, gold = dAu$R, silver = dAg$R), 
    id = "angle")

tir <- asin(sqrt(parametersAu$epsilon[[length(parametersAu$epsilon)]])/sqrt(parametersAu$epsilon[[1]])) * 
    180/pi

ggplot(m) + geom_vline(aes(xintercept = x), data = data.frame(x = tir), linetype = 2, 
    color = "grey50") + geom_path(aes(angle, value, color = variable)) + labs(colour = "material") + 
    scale_color_brewer(palette = "Set1") + scale_y_continuous("Reflectivity", 
    expand = c(0, 0), limits = c(0, 1)) + scale_x_continuous("Internal angle /degrees", 
    expand = c(0, 0), limits = c(0, 90), breaks = sort(c(seq(0, 90, by = 15), 
        round(tir, 1)))) + theme_bw()
```

![plot of chunk unnamed-chunk-4](figure/unnamed-chunk-4.png) 


#### Position of the reflectivity minimum


```r
ddply(m, .(variable), summarize, spp = angle[which.min(value)])
```

```
##   variable   spp
## 1     gold 44.44
## 2   silver 43.58
```

