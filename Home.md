Welcome to the **be_scan** wiki!

*be_scan* is a scanner library for finding **forensic artifacts** in data.  Here are some features:

* *be_scan* finds classes of artifacts such as email addresses.
* *be_scan* is written in C++ and uses scanners adapted from scanners in *bulk_extractor*.
* The *be_scan* library offers **C++**, **Python**, and **Java** interfaces.
* In future, *be_scan* will support **decompression** such as zip decompression.

*be_scan* is intended for use in a **map/reduce** cluster where media images are in a distributed file system such as HDFS.

## Download

    git clone https://github.com/NPS-DEEP/be_scan.git

## Setup
The build environment and requisite packages must be installed.  For an example of packages that may be required, please see [Installing hashdb](https://github.com/NPS-DEEP/hashdb/wiki/Installing-hashdb).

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

## Using the *be_scan* interfaces
The *be_scan* interfaces include the scanner itself and returned artifact data.  Here is a typical work flow:
* Create a scanner instance by passing in the set of scanners to use (currently, only email) and a buffer of data to scan.
* Obtain and use artifacts by calling `next_artifact` (Python or C++) or `nextArtifact` (Java) until you get an empty artifact, meaning the scanning is done.

For example usage, please see the unit test files at `test/basic_tests.cpp`, `python_bindings/test_be_scan.py`, or `java_bindings/Tests.java`.

## *be_scan* Library Setup
To run your code with *be_scan*, compile or configure your system depending on the language you are using:
### Java
To use the Java bindings your Java program must:

* Include the `be_scan_jni.jar` file when you compile your Java code.  This file is located under the `share` directory set by `configure`, for example `$home/local/share`.
* Load the `libbe_scan_jni.so` shared object file when your Java code starts to run.  This file is located under the `lib` directory set by `configure`, for example `$home/local/lib`.

### Python
The `PYTHONPATH` system variable may be set to allow *be_scan* interface files `be_scan.py` and `_be_scan.so` to be visible at the command prompt.  The path to these resources depends on the prefix path set by `configure`.  We recommend that you add your `PYTHONPATH` settings to your `~/.bashrc` file for easy access to these resources.  Here are likely settings:

* Example user setting: `export PYTHONPATH=$HOME/local/lib/python2.7/site-packages:$HOME/local/lib64/python2.7/site-packages:$PYTHONPATH`.
* Example administrator setting: `export PYTHONPATH=/usr/local/lib/python2.7/site-packages:/usr/local/lib64/python2.7/site-packages:$PYTHONPATH`.

### C++
Compile against header file `be_scan.hpp`.  Link against shared object library file `libbe_scan.so`.  These files are installed by running `make install` into directories set by `configure`, for example `$HOME/local/include` and `$HOME/local/lib`.

## *artscan*
*be_scan* comes with *artscan*, a tool useful for scanning for an artifact at a particular position in a file.  This tool is available for spot-checking and validation.  This tool is written in Python.  To install it, please perform the *be_scan* library setup for Python, and also set your `PATH` variable to point to it.  For a user setting install, this might be: `export PATH=$HOME/local/bin:$PATH`.  For an administrator setting install, *artscan* should already be visible.