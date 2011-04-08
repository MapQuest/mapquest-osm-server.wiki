# About

This is an experimental map data server from the [Open Street
Map][osm] project.

- The server supports most of the read operations on map data defined by
  [version 0.6][osmapi] of the OSM API (see [[SupportedRequests]] for the
  precise list).
- For its data store, the server currently uses [Membase][membase], a
  scalable distributed key/value store.  Support for other scalable
  key/value stores should be easy to add.

## Further Reading

<table width="100%">
 <thead>
  <tr>
    <th align="left">Page</th><th align="left">Description</th>
  </tr>
 </thead>
 <tbody>
   <tr>
    <td>[[Architecture]]</td><td>Overview of the architecture.</td>
   </tr>
   <tr>
    <td>[[SupportedRequests]]</td><td>List of supported HTTP requests</td>
   </tr>
 </tbody>
</table>

<!-- Reference Links -->

 [membase]:    http://www.membase.org/ "Membase"
 [osm]:	       http://www.openstreetmap.org/ "Open Street Map"
 [osmapi]:     http://wiki.openstreetmap.org/wiki/API_v0.6 "OSM API v0.6"
 [python]:     http://www.python.org/ "The Python Language"
