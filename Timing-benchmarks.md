Timing benchmarks are now in [`./tests/timing-benchmark.R](https://github.com/osmdatar/osmdata/blob/master/tests/timing-benchmark.R), running which produces this output:
```
SF: Median times (in ms) for ( points lines multipolygons other_relations ):
        ( 71.94849 71.66801 80.31808 70.75373 ); total =  294.6883 
osmdata: Median time =  508.9555  ms

osmdata took  1.727098  times longer to extract  5.012888  times as much data
```
And note that it really does extract more useful data, as detailed [in this wiki page](https://github.com/osmdatar/osmdata/wiki/sf-comparisons).

Without the time-consuming construction of `sp` objects, `osmdata` does the same in 429ms, so conversion to `sp` takes around 15% of total processing time, yet `osmdata` is still slower than GDAL. I'm pretty sure this is because `osmdata` uses a generic `XML` parser, and writing a dedicated one for the specific structure of OSM data would speed things up considerably. That's a future project ... 