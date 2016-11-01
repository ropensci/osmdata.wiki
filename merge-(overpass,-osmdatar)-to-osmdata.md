# 0 Timing benchmarks

First get the raw XML text data from the overpass query:
```
bbox <- "(51.5,-0.1,51.52,-0.08)"
key <-'[highway]'
query <- paste0 ('(node', key, bbox, ';way', key, bbox, ';rel', key, bbox, ';')
url_base <- 'http://overpass-api.de/api/interpreter?data='
query <- paste0 (url_base, query,');(._;>;);out;')
dat <- httr::GET (query, timeout=60)
doc_txt <- httr::content (dat, "text", encoding='UTF-8') 
doc_xml <- xml2::read_xml (httr::content (dat, as="text", encoding="UTF-8"))
xml2::write_xml (doc_xml, file="export.osm") # for `sf::st_read ()`
```
Benchmarks then rely on both `osmdatar` and `overpass` to be loaded locally with `devtools::load_all (pkg, export_all=TRUE)`.


### 0.1 `osmdata` benchmark
```
microbenchmark::microbenchmark ( dat <- osmdata::rcpp_get_lines (doc_txt) , times=100L) )
```

### 0.2 `overpass` benchmark
This is very slow and only a rough estimate is obtained from a single repeat
```
fn <- function (doc)
{
   osm_nodes <- process_osm_nodes (doc)
   osm_ways <- process_osm_ways (doc, osm_nodes)
   osm_ways_to_spldf (doc, osm_ways)
}
microbenchmark::microbenchmark ( dat <- fn (doc_xml), times=1L )
```

### 0.3 [`sf`](https://github.com/edzer/sfr) benchmark

Note that `osmdata` currently returns `sp` objects, while `sf` returns `sf` objects. Creation of the latter is likely quicker (among other reasons because they are S3 rather than S4 objects), so these comparisons are not yet truly direct.

Note also that the straight `sf` benchmark reads data from the `export.osm` file generated above. This timing ignores the time required to write this file to disk. Two timings are thus benchmarked here, with and without the time required to write file to disk.

```
microbenchmark::microbenchmark ( dat <- sf:::st_read ("export.osm", layer="lines", quiet=TRUE) , times=101L)
microbenchmark::microbenchmark ( 
   xml2::write_xml (doc_xml, file="export.osm")
   dat <- sf:::st_read ("export.osm", layer="lines", quiet=TRUE) , times=101L)
```


### 0.4 Results

Median times are ...

| method | time (ms) |
| ----- | ----- |
| overpass | 65000 |
| osmdata | 369 |
| sf (without write) | 231 |
| sf (with write) | 255 |

And `osmdatar` loses ...