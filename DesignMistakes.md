## About

This page contains information about implementation approaches that were tried but which did not work well.

## Using CouchDB's 'views'

In an earlier version of this server I had used a [CouchDB][] backend to store map data.   The `/map` API was implemented by using CouchDB's [views][couchdbviews].

The reasons I abandoned this approach were:

1.  CouchDB's [views][couchdbviews] turned out to be slow, causing the `/map` call to take several
    hundreds of milliseconds to complete.  This was well over my design goal.
2.  [CouchDB][]'s on-disk storage scheme seemed to need a large amount of disk space.  Given that the
    size of the OSM dataset is already large (over one billion nodes, nearly a hundred million ways,
    and growing), these high overheads were a concern.
3.  [CouchDB][] uses HTTP based access; every data store access was thus high overhead.

<!-- References -->

 [couchdb]: http://couchdb.apache.org/ "Apache CouchDB"
 [couchdbviews]: http://wiki.apache.org/couchdb/Introduction_to_CouchDB_views "CouchDB Views"