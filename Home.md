## About

This is an experimental API server for [Open Street Map][osm] map
data.

- The server supports most of the read operations on map data defined by
  [version 0.6][osmapi] of the OSM API (see [[SupportedRequests]] for the
  precise list).
- For its data store, the server currently uses [Membase][membase], a
  scalable distributed key/value store.  Support for other scalable
  key/value stores should be easy to add.
- The server has been designed to be easy to scale out horizontally.

## Further Reading

<table width="100%">
 <thead>
  <tr>
    <th align="left">Page</th><th align="left">Description</th>
  </tr>
 </thead>
 <tbody>
   <tr>
    <td>[[Overview]]</td><td>An overview of the implementation.</td>
   </tr>
   <tr>
    <td>[[DeploymentInstructions]]</td><td>How to deploy the server.</td>
   </tr>
   <tr>
    <td>[[ProvisioningInformation]]</td><td>Sizing information for running a server.</td>
   </tr>
   <tr>
    <td>[[Roadmap]]</td><td>The steps going forward.</td>
   </tr>
   <tr>
    <td>[[SupportedRequests]]</td><td>The list of supported HTTP requests.</td>
   </tr>
 </tbody>
</table>

<!--  Reference Links  -->

 [membase]:    http://www.membase.org/ "Membase"
 [osm]:	       http://www.openstreetmap.org/ "Open Street Map"
 [osmapi]:     http://wiki.openstreetmap.org/wiki/API_v0.6 "OSM API v0.6"
 [python]:     http://www.python.org/ "The Python Language"
