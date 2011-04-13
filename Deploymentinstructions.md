## About

This wiki page describes how to install and maintain an instance of
this server.

## Note

Currently, the 'front-end server' and the 'ingestion tool' (the wiki
page [[Overview]] describes what these are) work "in-place" in the
source tree.  An install-friendly package is yet to be created; see
ticket [#5][issue5].

## Software Dependencies

The server uses the following software packages:

1. The [Python][], programming language.
1. [Tornado][], a [Python][] web server framework, for the front-end.
1. [lxml][], a [Python][] XML parsing library, used by both the
   front-end and the ingestion tool.
1. [Membase][], a scalable, distributed key/value store, used as the
   data store.
1. [Python Geohash][pygeohash], a geohashing library.
1. [Python Memcache][pymemcache], a [Memcache][] interface for [Python][], used to connect to the [Membase][] server, in compatibility mode.
1. [Py.Test][pytest], a test framework.

## Setup

The procedure to bring up the server is as follows.

1. Install the dependencies listed above.
1. Checkout the server source from [GitHub][].
```shell    
% git clone git://github.com/MapQuest/mapquest-osm-server.git
```
1. Edit the file `src/python/config/osm-api-server.cfg`, and change
   the `dbhost` configuration item in section `membase` to point to
   where your [Membase][] instance lives.  The default configuration
   assumes that your membase server is running on localhost.
1. Download a [planet.osm][osmplanet] dump or subset thereof, for
   example, from <http://geofabrik.de/>.
1. Load in the downloaded planet file using the `db-mgr` tool:
```shell    
% cd src/python
% ./db-mgr PATH-TO-THE-DOWNLOADED-PLANET
```
1.  Run the front-end of the server:
```shell
% sudo ./front-end
```
    The server listens for API requests on port 80 by default.  The
    configuration item `port` in the configuration section `front-end`
    can be used to change this.
1.  Check operation of the server.  Assuming that the default
    configuration, you could try:
```shell
% curl http://localhost/api/capabilities
<?xml version='1.0' encoding='utf-8'?>
<osm version="0.6" generator="OSM API Server Prototype 0.6">
 <api>
   <version minimum="0.6" maximum="0.6"/>
    <area maximum="180.0"/>
    <tracepoints per_page="5000"/>
    <waynodes maximum="2000"/>
    <changesets maximum_elements="50000"/>
    <timeout seconds="300"/>
 </api>
</osm>
```
    The wiki page [[SupportedRequests]] lists the current set of APIs supported.

<!-- References -->

 [github]: http://www.github.com/ "GitHub"
 [issue5]: https://github.com/MapQuest/mapquest-osm-server/issues/5 "Issue 5"
 [lxml]: http://lxml.de/ "XML Processing Library"
 [Membase]: http://www.membase.org/ "Membase"
 [memcache]: http://memcached.org/ "Memcache"
 [osmplanet]: http://wiki.openstreetmap.org/wiki/Planet.osm "OSM Planet"
 [pygeohash]: http://pypi.python.org/pypi/python-geohash "Geohashing library"
 [pymemcache]: http://pypi.python.org/pypi/python-memcached/ "Memcache interface"
 [pytest]: http://www.pytest.org/ "Py.Test"
 [Python]: http://www.python.org/ "The Python Programming Language"
 [Tornado]: http://www.tornadoweb.org/ "The Tornado Web Server"
