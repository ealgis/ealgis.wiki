Much reading on vector tiles has been done.

**tl;dr Ultimately, we rolled out own using a combination of [Javi Santana's work](http://javisantana.com/2015/03/22/vector-tiles.html) and a few of our own optimisations.**

We're currently serving these as GeoJSON tiles (gzipped and generalised). [mapbox-vector-tile](https://github.com/tilezen/mapbox-vector-tile) let's us create MVTs in Python-land, but it's quite an overhead. So we'll wait until the next release of PostGIS lands with ST_AsMVT() and look to switch to that then.

Broadly, there are two approaches:

- Serve them straight from the source (PostGIS, Shapefiles, ...)
- Serve them from a pre-generated cache (MBTiles, ...)

There's a full list of parsers, clients, and servers at [awesome-vector-tiles](https://www.diycode.cc/projects/mapbox/awesome-vector-tiles).

# Some good background reading on vector tiles:

- [Tiled vectors update, with math](http://mike.teczno.com/notes/vector-tile-rendering-numbers.html) (2013)
- [The liberty of PostgreSlessness: tiled vectors in Mapnik](http://mike.teczno.com/notes/postgreslessness-mapnik-vectiles.html) (2013)
- [An in-depth analysis of dynamically rendered vector-based maps with WebGL using Mapbox GL JS](http://www.diva-portal.org/smash/get/diva2:851452/FULLTEXT02)
- [Creating Vector Polygons with rendering performance like GISCloud?](http://gis.stackexchange.com/questions/15240/creating-vector-polygons-with-rendering-performance-like-giscloud) (Good discussion of more advanced techniques such as removing 1px wide features and generalisation)
- [Eating The Elephant In Small Bites - An introduction to vector tiling and map reduce in PostGIS](http://dimensionaledge.com/intro-vector-tiling-map-reduce-postgis/)
- [mapbox/vector-tiles - How does overzooming work?](https://github.com/mapbox/vector-tiles/issues/21)
- [Vector tiles remixed](http://gdunlop.github.io/Vector-tiles-remixed/)
- [Simplify polygons without creating slithers](http://philmikejones.me/2016/09/29/simplify-polygons-without-creating-slithers/)
- [Hosting MBTiles maps, fast and cheap](http://www.grigory.ca/2014/07/hosting-maps-fast-and-cheap/)
- [8-bit NYC](http://8bitcity.com/map?New%20York)
- [Data analysis with vector tiles](http://anand.codes/talks/foss4gna-2016)
- [Getting intersections the faster way](http://postgis.net/2014/03/14/tip_intersection_faster/)

# Vector Tile Servers - From Source

- [Paul Norman's review of vector tile servers](http://www.paulnorman.ca/blog/2016/11/serving-vector-tiles/)
- [Tegola](http://tegola.io/) (Written in Go, actively maintained. Very fast serving of MVTs. Doesn't do anything advanced like simplification or removing invisible features and redundant coordinates yet [unless thats in MVT?])
- [t-rex](https://github.com/pka/t-rex) Like Tegola, but written in Rust.
- [Javi Santana's approach to serving tiles directly from PostGIS](http://javisantana.com/2015/03/22/vector-tiles.html) (c.f. [cartodb-postgresql](https://github.com/CartoDB/cartodb-postgresql/blob/091aea088e1d37290dbac9d602256d0ececd50bb/scripts-available/CDB_XYZ.sql))
- [Utilery](https://github.com/tilery/utilery) (Python-based and no longer active, but had some good optimisation smarts)
- [PGRestAPI](https://github.com/spatialdev/PGRestAPI) (Node.js REST API for PostGres Spatial Entities. AKA: SpatialServer - c.f. [Self-hosting Mapbox vector tiles](http://gis.stackexchange.com/questions/125037/self-hosting-mapbox-vector-tiles))
- [Adding GeoJSON and MVT to the PostGIS HTTP API](http://fuzzytolerance.info/blog/2016/07/31/Adding-GeoJSON-and-MVT-to-PostGIS-HTTP-API/) (Node.js)
- [PostGIS to Protobuf (with vector tiles)](http://frankrowe.org/posts/2015/03/17/postgis-to-protobuf.html) (Node.js with node-mapnik from GeoJSON)
- [TileSplash](https://github.com/faradayio/tilesplash) (Node.js - a one-person hobby project)
- [Hugh Saalman's example of delivering vector data from PostGIS via PostGIS RESTful Web Service](https://github.com/minus34/LeafletTest) (c.f. [Hugh's blog post accompanying this](https://georabble.org/2012/05/31/the-boundary-mappers-cookbook/))


# Vector Tile Servers - From Cache

- [Tippecanoe](https://github.com/mapbox/tippecanoe) (C++ based and quite fast - create a ~490mb SA1 geometry cache in < 60s. Loaded with smarts and does a whole bunch of really advanced optimisations - c.f. [docker-tippecanoe](https://github.com/topopotamus/docker-tippecanoe) and [togeojsontiles](https://github.com/bartromgens/togeojsontiles))
  - [vt-grid - Build up a pyramid of vector tiles by aggregating quantitative data into grids at lower zooms](https://www.npmjs.com/package/vt-grid)
  - [Are the tiles in *.mbtiles files pbf format?](https://github.com/osm2vectortiles/osm2vectortiles/issues/433) and [tileInfo.js](https://github.com/osm2vectortiles/osm2vectortiles/blob/master/tools/compare/tileInfo.js)
- [Landez](https://github.com/makinacorpus/landez/) (Python based thing that builds MBTiles files)
- [Tilelive - Fast interface to tiles with pluggable backends](https://github.com/mapbox/tilelive) (A modular Node.js server for serving vector tiles from a wide range of backends)
- [TileStache](http://tilestache.org/)

[python-mbtiles - Python tools for working with mbtiles databases](https://github.com/perrygeo/python-mbtiles)
[django-mbtiles - Serve maps from MBTiles files using Django](https://pypi.python.org/pypi/django-mbtiles)

## Tippecanoe

```
tippecanoe -o australia.mbtiles layer-from-gpkg-min.geojson
tippecanoe -o southwest-wa2.mbtiles layer-from-gpkg-southwest-wa.geojson
tile-join -o southwest-wa-tile-joined2.mbtiles -x fid -c southwest-wa-csv.csv southwest-wa.mbtiles
```

## Tegola
Super fast. No advanced stuff. Adding new layers requires a server reload.

- [Geometry clipping](https://github.com/terranodo/tegola/issues/56)
- [Dynamic configuration](https://github.com/terranodo/tegola/issues/58)
- [Add ability to reload config at runtime](https://github.com/terranodo/tegola/issues/57)

There's [a Dockerfile here](https://hub.docker.com/r/terranodo/tegola/~/dockerfile/) and a PR to add it to the repo [over here](https://github.com/terranodo/tegola/pull/93).


# Misc

- [postgis-vt-util - Postgres helper functions for making vector tiles](https://github.com/mapbox/postgis-vt-util)

# Nginx and Memcached

- [Nginx and Memcached, a 400% boost!](https://www.igvita.com/2008/02/11/nginx-and-memcached-a-400-boost/)
- [HTTP caching with Nginx and Memcached](http://blog.octo.com/en/http-caching-with-nginx-and-memcached/)
- [http://blog.octo.com/en/http-caching-with-nginx-and-memcached/](https://www.safaribooksonline.com/library/view/facebook-cookbook/9780596156695/ch04s08.html)
- [SO/nginx memcached](http://stackoverflow.com/questions/13232742/nginx-memcached)
- [How to configure NGINX with Memcached to serve HTML](http://stackoverflow.com/questions/5150995/how-to-configure-nginx-with-memcached-to-serve-html)
- [Passengers standalone's nginx configuration adds unexpected extra caching directives to non-fingerprinted asset filenames](https://github.com/phusion/passenger/issues/1225)

# MapBox Vector Tile
Install was a bit fiddly due to requirements for libgeos and a specific version of Protobuf.

```
apt-get update
apt-get install libgeos-dev
pip install mapbox_vector_tile

pip uninstall protobuf
pip install protobuf==3.0.0a3
```

**NB:** Protobuf version identified from [Utilery](https://github.com/tilery/utilery/blob/master/requirements.txt).


# Colour Pickers

https://github.com/callemall/material-ui/issues/3790

- https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/color
- https://github.com/casesandberg/react-color
- https://github.com/adhbh/react-color-selector
  - https://casesandberg.github.io/react-color/
  - https://github.com/casesandberg/react-color/issues/322