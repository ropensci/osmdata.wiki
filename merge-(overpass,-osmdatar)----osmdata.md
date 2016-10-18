# 0 Timing benchmarks (pre-merge)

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
```
Benchmarks then rely on both `osmdatar` and `overpass` to be loaded locally with `devtools::load_all (pkg, export_all=TRUE)`.


### 0.1 `osmdatar` benchmark
```
microbenchmark::microbenchmark (
   dat <- osmdatar:::rcpp_get_lines (doc_txt) , times=100L)
)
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

### 0.3 `sfr` benchmark

This is **not** a direct comparison because the raw data from the query must first be stored in a PostgreSQL database. This step effectively converts the XML data to a more efficient storage format, yet does so outside of the benchmark timing. Thus both `osmdatar` and `overpass` actually do more work.

The conversion can be accomplished by downloading the data directly from overpass as `dat.geojson`, then:
```
>  ogr2ogr -f "PostgreSQL" PG:"dbname=postgis user=postgres" "dat.geojson"\
>  -nln "osm_table"
```
Then within `R`:
```
library (RPostgreSQL)         
conn <- dbConnect (PostgreSQL(), dbname = "postgis")   
microbenchmark::microbenchmark (
   sf <- st_read_db (conn, query = "select * from osm_table"), times=100L
)
dbDisconnect (conn)
```

### 0.4 Results
| method | time (ms) |
| ----- | ----- |
| overpass | 65000 |
| osmdatar | 378 |
| sfr | 301 |

And `osmdatar` is indeed almost as fast as `sfr`, but as said, `osmdatar` is actually doing all pre-processing while `sfr` farms much of the pre-processing out to generate the PostgreSQL database in the first place, so `osmdatar` does a lot more work in not much more time at all.