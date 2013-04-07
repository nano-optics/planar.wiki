Local field enhancement factors for a dipole near or inside a multilayer




#### Setting up


```r
library(planar)
library(ggplot2)
require(reshape2)
require(plyr)
```




```r
m <- field_profile(lambda = 633, theta = 44 * pi/180, polarisation = "p", thickness = c(0, 
    50, 0), dmax = 400, res = 5000, epsilon = list(1.5^2, -12 + (0+1i), 1^2), 
    displacement = TRUE)
```




```r

limits <- ddply(m, .(L1), summarize, xmin = min(x), xmax = max(x), ymin = -Inf, 
    ymax = Inf)

ggplot(m) + facet_grid(variable ~ ., scales = "free") + geom_rect(aes(xmin = xmin, 
    ymin = ymin, xmax = xmax, ymax = ymax, fill = factor(L1)), data = limits, 
    alpha = 0.2) + geom_path(aes(x, value, colour = factor(L1))) + scale_x_continuous("x /nm", 
    expand = c(0, 0)) + scale_y_continuous("LFIEF", expand = c(0, 0)) + geom_hline(yintercept = 0) + 
    scale_colour_brewer("", palette = "Set1") + scale_fill_brewer("", palette = "Pastel1") + 
    theme_minimal()
```

![plot of chunk plot](internalfield/plot.png) 

