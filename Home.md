Welcome to the **be_scan** wiki!

*be_scan* is a scanner library for finding **forensic artifacts** in data.  Here are some features:

* The *be_scan* library decouples heavyweight compute-intensive scanning from artifact management, allowing you to handle artifacts your own way using **Python** or **Java**.
* *be_scan* finds *classes* of artifacts such as *email* addresses.
* *be_scan* is written in C++ and uses scanners adapted from scanners in *bulk_extractor*.
* The *be_scan* library offers **C++**, **Python**, and **Java** interfaces.
* *be_scan* supports **decompression** such as zip decompression.
* *be_scan* uses the simplified [**NPS-DEEP lightgrep_wrapper**](https://github.com/NPS-DEEP/lightgrep_wrapper) library, so adding new scanners or porting scanners from **bulk_extractor** is straightforward.

Currently, *be_scan* contains an **email** scanner and **zip** and **gzip** decompression scanners.

**Multiple Processors**:
*be_scan* works well in a system with **multiple processors** because scanners run concurrently.  For example **Python** tool [artscan_multi.py](https://github.com/NPS-DEEP/be_scan/blob/master/python_bindings/artscan_multi.py) uses *be_scan* to recursively scan a media image file using multiple processors to find artifacts.  For instructions on using this tool, please see [[Scanning using artscan_multi.py]].

**Map/Reduce**:
*be_scan* works well in a compute cluster where media images are in a distributed file system such as **HDFS**.  For example a **Java**-based scanner using *be_scan* with **Spark** and **Hadoop** on a compute cluster is available here: [*spark_be_scan*](https://github.com/NPS-DEEP/spark_be_scan).

*be_scan* runs on Linux-based systems such as CentOS, Fedora, Red Hat.  Although *be_scan* has not been ported to work with MacOS or Windows, the port should be straightforward.

## Download

    git clone https://github.com/NPS-DEEP/be_scan.git

## Setup
The build environment and requisite packages must be installed.  The following setup is recommended for Fedora 25.  For your system, syntax may vary:

    sudo dnf update
    sudo dnf groupinstall development-tools
    sudo dnf install gcc-c++
    sudo dnf install openssl-devel
    sudo dnf install bzip2-devel
    sudo dnf install zlib-devel
    sudo dnf install swig
    sudo dnf install python-devel
    sudo dnf install libtool

## Build and install locally

    cd be_scan
    ./bootstrap.sh
    mkdir build; cd build
    ../configure --prefix=$HOME/local/ --exec-prefix=$HOME/local CPPFLAGS=-I$HOME/local/include/ LDFLAGS=-L$HOME/local/lib
    make
    make install

The build may be checked by typing `make check`.  All tests should pass.

Currently, `make install` must be run before `make check` for Python tests to pass.

## Build and install as administrator
Same as installing locally, but for `configure`, just type `../configure`.

## Tests
You may validate your **C++**, **Python**, and **Java** installation by typing `make check`.  You must type `make install` first for Python tests to pass because Python tests require packages from `PYTHONPATH`.

## Using the *be_scan* interfaces
The *be_scan* interfaces include the scanner itself and returned artifact data.  Here is a typical work flow:
* Create a scanner instance by passing in the set of scanners to use and a buffer of data to scan.  Call `available_scanners` for a complete list.
* Obtain and use artifacts by calling `next()` until you get an empty artifact, meaning the scanning is done.  Artifacts from decompression (zip/gzip) contain buffers that must be cleared or else you will have a memory leak.  Specifically, if `has_new_buffer()` is `true` then call `delete_new_buffer`.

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

## *be_scan* Tools
*be_scan* provides the following tools:

* *artscan.py* -- Scan a file for artifacts, recursively scanning into uncompressed zip and gzip regions.
* *artscan_multi.py* -- Same as *artscan.py* but with multiple concurrent processes for improved performance.

To install these tools, please perform the *be_scan* library setup for Python, described above, and also please set your `PATH` variable to point to the *bin/* directory where it is installed.  For a user setting install, this might be: `export PATH=$HOME/local/bin:$PATH`.  For an administrator setting install, the *artscan.py* tool should already be visible.