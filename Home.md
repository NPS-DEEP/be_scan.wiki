Welcome to the **be_scan** wiki!

*be_scan* is a library API of scanners that find and store artifacts into a database.  Here are some features:

* *be_scan* finds classes of artifacts such as email addresses.
* The scanners are written in C++ and are adapted from scanners in *bulk_extractor*.
* The *be_scan* API includes a Java interface.  A Python interface may also be offered.

*be_scan* is intended to be used in a map/reduce cluster where media images are in a distributed file system such as HDFS.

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

## Using the *be_scan* API
The *be_scan* API includes the scanner itself and returned artifact data.  Here is a typical work flow:
* Create a scanner instance by passing in the set of scanners to use (currently, only email) and a buffer of data to scan.
* Obtain and use artifacts by calling `next_artifact` (C++) or `nextArtifact` (Java) until you get an empty artifact, meaning the scanning is done.

For example usage, please see file `test/basic_tests.cpp` (C++) or `java_bindings/Tests.java` (Java).

## Integrating *be_scan* with Java
To use the Java bindings your Java program must:

* Include the `be_scan_jni.jar` file when you compile your Java code.  This file is located under the `share` directory set by `configure`, for example `$home/local/share`.
* Load the `libbe_scan_jni.so` shared object file when your Java code starts to run.  This file is located under the `lib` directory set by `configure`, for example `$home/local/lib`.

## Using *be_scan* with C++
Compile against header file `be_scan.hpp`.  Link against shared object library file `libbe_scan.so`.  These files are installed by running `make install` into directories set by `configure`, for example `$HOME/local/include` and `$HOME/local/lib`.
