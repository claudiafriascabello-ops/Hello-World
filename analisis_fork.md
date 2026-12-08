analisis_fork-Rmd
================
Claudia Frías Cabello
2026-12-08

Contribución reproducible sobre repositorio forkeado.

``` r
library(ggplot2)

mtcars |>
  ggplot(aes(x = am, y = mpg, colour = am))+
  geom_boxplot()
```

    ## Warning: Orientation is not uniquely specified when both the x and y aesthetics are
    ## continuous. Picking default orientation 'x'.

    ## Warning: Continuous x aesthetic
    ## ℹ did you forget `aes(group = ...)`?

    ## Warning: The following aesthetics were dropped during statistical transformation:
    ## colour.
    ## ℹ This can happen when ggplot fails to infer the correct grouping structure in
    ##   the data.
    ## ℹ Did you forget to specify a `group` aesthetic or to convert a numerical
    ##   variable into a factor?

![](analisis_fork_files/figure-gfm/unnamed-chunk-1-1.png)<!-- -->
