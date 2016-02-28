## Tamm plasmons
_baptiste Auguié -- 28 February, 2016_



We start by loading the `tamm` package, 

```r
library(planar)
opts_chunk$set(fig.path="sppdispersion/",
               warning=FALSE,error=FALSE,message=FALSE,tidy=FALSE)
library(ggplot2)
theme_set(theme_minimal() + theme(panel.border=element_rect(fill=NA)))
# prettier palette
palette(palette_tamm)

scale_colour_discrete <- function(...) 
  scale_colour_brewer(..., palette="Set1")

scale_fill_discrete <- function(...) 
  scale_fill_manual(..., values=palette())
```
and creating a multilayer structure via the high-level `tamm_stack` function (`tamm_stack_ir` has suitable default values for typical AlAs/GaAs semi-conductors used in the near-infrared). We can straight-forwardly visualise the structure by plotting it,

```r
dbr <- dbr_stack()
autoplot(dbr)
```

![plot of chunk structure](sppdispersion/structure-1.png) 

```r
tamm <- tamm_stack_ir(pairs=13, dm=100)
(p <- autoplot(tamm))
```

![plot of chunk structure](sppdispersion/structure-2.png) 
The far-field properties (reflectance, transmittance, absorbance) can be simulated with the following function, the output in long-format being directly fed to ggplot2,

```r
ff <- simulate_ff(s=tamm, wavelength=seq(600, 1200))
head(ff)
```

```
##   wavelength angle         R           T         A
## 1        600     0 0.8684411 0.003346539 0.1282123
## 2        601     0 0.8733782 0.003216653 0.1234051
## 3        602     0 0.8777337 0.003101746 0.1191645
## 4        603     0 0.8814546 0.003003114 0.1155422
## 5        604     0 0.8845160 0.002921330 0.1125627
## 6        605     0 0.8869135 0.002856440 0.1102301
```

```r
mff <- melt(ff, meas=c("R","T","A"))
ggplot(mff, aes(wavelength, value, colour=variable))+
  geom_line() +
  scale_y_continuous(lim=c(0,1), expand=c(0,0)) +
  labs(x = "wavelength /nm", y="")
```

![plot of chunk ff](sppdispersion/ff-1.png) 

```r
optimum <- subset(ff, A == max(A))
optimum
```

```
##     wavelength angle           R           T         A
## 407       1006     0 0.002592158 0.004540672 0.9928672
```
The spectral position of the Tamm mode having been isolated, we can visualise the electric field profile inside the structure and superpose it to the geometry,

```r
nf <- simulate_nf(s=tamm, wavelength=optimum$wavelength)
head(nf)
```

```
##           x         I id material
## 1 0.0000000 0.9416307  1       n3
## 2 0.0000000 0.9416307  2       n3
## 3 0.2363626 0.9407434  2       n3
## 4 0.4727252 0.9398634  2       n3
## 5 0.7090878 0.9389910  2       n3
## 6 0.9454505 0.9381261  2       n3
```

```r
p + geom_line(aes(x, I), data=nf) +
  scale_y_continuous(expression("|E|"^2), expand=c(0,0))
```

![plot of chunk nf](sppdispersion/nf-1.png) 
