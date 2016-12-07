This document compares data structures returned by `osmdata` and `GDAL` via `sf`. 

## Download OSM file

`GDAL/sf` requires a `.osm` file to be downloaded first:
```
> q <- osmdata::opq (bbox=c(-0.12,51.51,-0.11,51.52))
> q <- osmdata::add_feature (q, key='building')
> qstr <- paste0 (c (q$features, q$suffix),collapse="\n") # from osmdata::overpass_query
> base_url <- "http://overpass-api.de/api/interpreter"
> dat <- httr::POST (base_url, body=qstr)
> doc_xml <- xml2::read_xml (httr::content (dat, as="text", encoding="UTF-8"))
> xml2::write_xml (doc_xml, file="export.osm")
```

## `sf` structure

Then examine its structure according to the `GDAL::OSMDriver`:
```
> sf::st_list ("export.osm")
Driver: OSM 
Available layers:
        layer_name       geometry_type features fields
1           points               Point       NA     10
2            lines         Line String       NA      9
3 multilinestrings   Multi Line String       NA      4
4    multipolygons       Multi Polygon       NA     25
5  other_relations Geometry Collection       NA      4
```
Then examine the structure of each of those layers in turn, starting with points.
```
> dim (sf::st_read ("export.osm", layer="points", quiet=TRUE))
[1] 137  11
```
These are unique points that aren't part of any of the other layers. Next, lines:
```
> dim (sf::st_read ("export.osm", layer="lines", quiet=TRUE))
[1] 12 10
```
The number of points in these 12 lines is:
```
>  li <- sf::st_read ("export.osm", layer="lines", quiet=TRUE)
> sum (sapply (sf::st_geometry (li), function (i) nrow (i)))
[1] 87
```
(Trying to get `multilinestrings` causes a core dump - don't do it! ~~I'll look into that and file an issue in `sf`.~~ Done with [this PR](https://github.com/edzer/sfr/pull/90))

Most of the data are in the `multipolygons` which contain:
```
> dim (sf::st_read ("export.osm", layer="multipolygons", quiet=TRUE))
[1] 560  26
> mp <- sf::st_read ("export.osm", layer="multipolygons", quiet=TRUE)
> sum (sapply (sf::st_geometry (mp), function (i) nrow (do.call (rbind, i [[1]]))))
[1] 6890
```
560 polygons comprising 6,890 (possibly non-unique) points.

Finally, there's a single `other_relations` object:
```
> or <- sf::st_read ("export.osm", layer="other_relations", quiet=TRUE)
> g <- sf::st_geometry (or) [[1]] # There's only one geometry here
> length (g)
```
Containing 2 objects (polygons in this case), with total number of points equal to
```
> sum (sapply (g, function (i) nrow (i [[1]])))
[1] 14
```

## `sf` summary

This gives these numbers -- noting again the potential non-uniqueness of points here! Also included are results from `object.size()`.

data | N | size (kB)
--- | --- | ---
points | 6,890 + 87 + 137 + 14 = 7,128 | 82
lines | 12 | 17
polygons | 560 + 2 = 562 | 678
other | 14 | 8
total | | 786

## `osmdata`

Then get exactly the same data the `osmdata` way:
```
> res <- overpass_query (q1) 
> res
Object of class 'osmdata' with:
  $bbox          : 51.51,-0.12,51.52,-0.11
  $overpass_call : The call submitted to the overpass API
  $timestamp     : [ Wed Dec  7 09:48:33 2016 ]
  $osm_points    : 'sp' SpatialPointsDataFrame   with 5071 points
  $osm_lines     : 'sp' SpatialLinesDataFrame    with 14 lines
  $osm_polygons  : 'sp' SpatialPolygonsDataFrame with 578 polygons
> object.size (res)
3942376 bytes
```
... or 3.942kB, which is over five times as much data as what `GDAL/sf` returns!

Numbers of points are in this case unique, so must be less than the `sf` total above. Interestingly, both lines and polygons should be unique in both cases, yet `osmdata` returns more in each case.