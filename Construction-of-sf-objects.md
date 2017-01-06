This document demonstrates construction of the three types of `sf` objects 
returned by the GDAL OSM driver: `POINTS`, `LINESTRING`s, AND `MULTIPOLYGON`s, 
read with `sf` like this:
```{r, eval=FALSE}
pts <- sf::st_read ("export.osm",layer="points")
lns <- sf::st_read ("export.osm",layer="lines")
ply <- sf::st_read ("export.osm",layer="multipolygons")
```
This document directly reflects the code of
`tests/testthat/test-sf-construction.R`, and exists just to add a few
explanatory comments on the importance of those tests. The code is translated
into `Rcpp` code to enable `osmdata` to directly return `sf` objects, and teh
tests ensure that the `sf` objects returned by `osmdata` are consistent with
those returned by `sf`.  

The following code currently needs the dev version of `sf`:

```{r, message=FALSE}
devtools::load_all ("/data/Dropbox/mark/code/forks/sfr", export_all=FALSE)
```

------

## Function definitions

The only `sf` function needed is this one from
[`sfg.R`](https://github.com/edzer/sfr/blob/master/R/sfg.R'):
```{r}
getClassDim <- function(x, d, dim = "XYZ", type) {
    stopifnot(d > 1)
    type = toupper(type)
    if (d == 2)
        c("XY", type, "sfg")
    else if (d == 3) {
        stopifnot(dim %in% c("XYZ", "XYM"))
        c(dim, type, "sfg")
    } else if (d == 4)
        c("XYZM", type, "sfg")
    else stop(paste(d, "is an illegal number of columns for a", type))
}
```

Two generic function are then required to make Simple Features Collections
(`sfc`) and Simple Features Objects (`sf`), largely taken from the repsective
functions [`sfc.R`](https://github.com/edzer/sfr/blob/master/R/sfc.R) and
[`sf.R`](https://github.com/edzer/sfr/blob/master/R/sf.R).
Note that these are simplified versions of the `sf` code because simple features
collections for OSM data are only ever of single objects.
```{r}
make_sfc <- function (x, type) {
    xvals <- if (is.matrix (x)) x [,1] else x [1]
    yvals <- if (is.matrix (x)) x [,2] else x [2]
    bb <- structure(rep(NA_real_, 4), names = c("xmin", "ymin", "xmax", "ymax"))
    bb [1:4] <- c (min (xvals), min (yvals), max (xvals), max (yvals))
    # The `ncol` here is from the fn `Mtrx()` in `sfg.R`
    n <- if (is.matrix (x))
            ncol (x)
        else
            length (x)
    if (length (n) > 1)
        stop ("Found multiple dimensions")
    if (type == "MULTIPOLYGON") x <- list (list (x))
    x <- structure (x, class = getClassDim(x, n, type=type))
    x <- list (x)
    attr (x, "n_empty") = sum(sapply(x, function(x) length(x) == 0))
    class(x) = c(paste0("sfc_", class(x[[1L]])[2L]), "sfc")
    attr(x, "precision") = 0.0
    attr(x, "bbox") = bb
    NA_crs_ = structure(list(epsg = NA_integer_, proj4string = NA_character_), class = "crs")
    attr(x, "crs") = NA_crs_
    x
}
```
```{r}
make_sf <- function (...)
{
    x <- list (...)
    sf = sapply(x, function(i) inherits(i, "sfc"))
    sf_column <- which (sf)
    row.names <- seq_along (x [[sf_column]])
    df <- if (length(x) == 1) # ONLY sfc
                data.frame(row.names = row.names)
            else # create a data.frame from list:
                    data.frame(x[-sf_column], row.names = row.names, 
                           stringsAsFactors = TRUE)

    object = as.list(substitute(list(...)))[-1L] 
    arg_nm = sapply(object, function(x) deparse(x))
    sfc_name <- make.names(arg_nm[sf_column])
    df [[sfc_name]] <- x [[sf_column]]
    attr(df, "sf_column") = sfc_name
    f = factor(rep(NA_character_, length.out = ncol(df) - 1), 
               levels = c ("constant", "aggregate", "identity"))
    # The right way to do it - not yet in "sf"!
    names(f) = names(df)[-ncol (df)]
    # The current, wrong way as done in sf:
    #names(f) = names(df)[-sf_column]
    attr(df, "relation_to_geometry") = f
    class(df) = c("sf", class(df))
    return (df)
}
```

-----------------

## sf::POINT

First confirm that these functions construct `sfc` point objects correctly.
```{r}
x <- make_sfc (1:2, type="POINT") # POINT
x2 = sf::st_sfc (sf::st_point(1:2))
identical (x, x2)
x <- make_sfc (1:3, type="POINT") # POINTZ
x2 = sf::st_sfc (sf::st_point(1:3))
identical (x, x2)
x <- make_sfc (1:4, type="POINT")
x2 = sf::st_sfc (sf::st_point(1:4)) # POINTZM
identical (x, x2)
```
Then construct equivalent full `sf` objects.  Note that the `sfc` objects need
to be constructed with identical names (`x`).
```{r}
x <- sf::st_sfc (sf::st_point(1:2))
identical (x, make_sfc (1:2, "POINT"))
x0 <- make_sf (x)
x1 <- sf::st_sf (x)
identical (x0, x1)
```
Then for `POINTZ`:
```{r}
x <- sf::st_sfc (sf::st_point(1:3))
identical (x, make_sfc (1:3, "POINT"))
x0 <- make_sf (x)
x1 <- sf::st_sf (x)
identical (x0, x1)
```
and `POINTZM` works as well.

The following section then adds fields to these simple objects.

## sf::POINT with fields

The following only works with my local `sf`, and fails for Edzer's current
version.

```{r}
x <- sf::st_sfc (sf::st_point(1:2))
x0 <- make_sf (a=3, b="blah", x)
x1 <- sf::st_sf (x, a=3, b="blah")
identical (x0, x1)
```
The following:
```{r}
attr (x1, "relation_to_geometry")
```
differ in Edzer's version, and give `b x` instead of `a b`.



----------------

## sf::LINES

OSM lines are collections of `sf::LINESTRING` objects.  The rest is largely
identical to the preceding code for points. First check that the `sfc` objects
are identical:
```{r}
x <- make_sfc (cbind (1:4,5:8), "LINESTRING")
x2 <- sf::st_sfc (sf::st_linestring (cbind (1:4, 5:8)))
identical (x, x2)
```
Then make the `sf` objects from these `sfc` objects, first without fields:
```{r}
x1 <- make_sf (x)
x <- sf::st_sfc (sf::st_linestring (cbind (1:4, 5:8)))
x2 <- sf::st_sf (x)
identical (x1, x2)
```
Then with fields:
```{r}
x <- make_sfc (cbind (1:4,5:8), "LINESTRING")
x1 <- make_sf (x, a=3, b="blah")
x <- sf::st_sfc (sf::st_linestring (cbind (1:4, 5:8)))
x2 <- sf::st_sf (x, a=3, b="blah")
identical (x1, x2)
```
Once again, the following values differ in Edzer's current `sf`:
```{r}
attr (x2, "relation_to_geometry")
```
where they are `b x` instead of `a b`.

----------------

## sf::MULTIPOLYGONS

OSM polygons are collections of `sf::MULTIPOLYGON` objects. First the
construction of `st_multipolygon` geometries the `sf` way:
```{r}
p1 <- matrix(c(0,0,10,0,10,10,0,10,0,0),ncol=2, byrow=TRUE)
pts <- list (list (p1))
mp <- sf::st_multipolygon (pts)
```
And the translation, which uses the function `MtrxSetSet()` from 
[`sfg.R`](https://github.com/edzer/sfr/blob/master/R/sfg.R), which does this:
```{r}
mp1 <- structure (pts, class=getClassDim (pts, ncol (p1), dim="XYZ",
                                          type="MULTIPOLYGON"))
identical (mp, mp1)
```
The conversion to `sfc`:
```{r}
xsf <- sf::st_sfc (mp) # needs 2 steps to get MULTIPOLYGON name correct
x <- make_sfc (p1, type="MULTIPOLYGON")
identical (x, xsf)
```
Then final conversion to `sf` (which requires passing `x` to `st_sf`):
```{r}
x <- sf::st_sfc (mp) 
xsf <- sf::st_sf (x)
x <- make_sfc (p1, type="MULTIPOLYGON")
x <- make_sf (x)
identical (x, xsf)
```

### Multipolygons with features

```{r}
x <- sf::st_sfc (mp) 
xsf <- sf::st_sf (x, a=3, b="blah")
x <- make_sfc (p1, type="MULTIPOLYGON")
x <- make_sf (a=3, b="blah", x)
identical (x, xsf)
```