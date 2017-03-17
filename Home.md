Welcome to the **be_scan** wiki!

*be_scan* is a library API of scanners that find and store artifacts into a database.  Here are some features:

* *be_scan* stores classes of artifacts in a Cassandra database.
* The Cassandra DB store can be replaced with another back end.
* The scanners are written in C++ and are adapted from scanners in *bulk_extractor*.
* The *be_scan* API includes a Java interface.  A Python interface may also be offered.

*be_scan* is intended to be used in a map/reduce cluster where media images are in a distributed file system such as HDFS.

Artifacts from new classes may be scanned by adding new scanner classes to the API, then re-scanning.

## Download

    git clone https://github.com/NPS-DEEP/be_scan.git

## Setup
The build environment and requisite packages must be installed.  For an example of packages that may be required, please see [Installing hashdb](https://github.com/NPS-DEEP/hashdb/wiki/Installing-hashdb).

For Cassandra, *be_scan* uses the DataStax C++ driver.  Install package from http://downloads.datastax.com/cpp-driver/ or build from source, http://datastax.github.io/cpp-driver/topics/building/, see https://github.com/datastax/cpp-driver.  For simple testing, include DataStax header file [cassandra.h](https://github.com/datastax/cpp-driver/blob/master/include/cassandra.h).

## Build and install locally

    cd be_scan
    ./bootstrap.sh
    mkdir build; cd build
    ../configure --prefix=$HOME/local/ --exec-prefix=$HOME/local CPPFLAGS=-I$HOME/local/include/ LDFLAGS=-L$HOME/local/lib
    make
    make install

The build may be checked by typing `make check`.  All tests should pass.

## Build and install as administrator
Same as installing locally, but for `configure`, just type `../configure`.

## Build with an alternate DB backend
*be_scan* can store artifacts in an alternate DB backend.  Type `configure --help` and look for `db_backend` for alternatives available.  Currently, `cassandra` and `stdout_db` are provided.  More backends may be added, see file `src/db.hpp`.  The default is `db_backend=cassandra`.

## Using *be_scan* with Java
To use the Java bindings your Java program must:

* Compile and link against the `be_scan_jni.jar` file.  This file is located under the `share` directory set by `configure`, for example `$home/local/share`.
* Load the `libbe_scan_jni.so` shared object file.  This file is located under the `lib` directory set by `configure`, for example `$home/local/lib`.

Example usage is available in file `java_bindings/Tests.java`.

## Using *be_scan* with C++
Link against `libbe_scan.so`.  This file is located under the `lib` directory set by `configure`, for example `$home/local/lib`.
