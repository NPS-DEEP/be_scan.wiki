Welcome to the be_scan wiki!

*be_scan* is a library of scanners useful for storing artifacts into a database.  Here are some features:

* *be_scan* stores scanned classes of artifacts in a Cassandra database.
* The DB store back end can be replaced with another back end.
* The scanners are written in C++ and are adapted directly from the scanners in *bulk_extractor*.

*be_scan* is intended to be used in a map/reduce cluster where media images are in a distributed file system such as HDFS.

Artifacts from new classes may be scanned by adding new scanner classes to the API, then running map/reduce over the new classes.  Over-scanning is acceptable since adding features is idempotent.
