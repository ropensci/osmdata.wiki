This page provides some examples of data to download, as use cases.

Let's try to download all the parks in Leeds, UK:

```
b = tmap::bb("Leeds")
q = opq(bbox = b) %>% 
  add_feature("leisure", "park")
p = overpass_query(query = q)
library(sp)
plot(p$osm_points)
mapview::mapview(p$osm_points)
mapview::mapview(p$osm_polygons)
```
