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

Additionally, lightgrep and lightgrep_wrapper must be downloaded, compiled, and installed.

### lightgrep
Install dependencies: Boost headers 1.49+ and ICU 1.48+, then:

    git clone --recursive git://github.com/LightboxTech/liblightgrep.git
    cd liblightgrep
    autoreconf -fi
    ./configure
    make -j4
    sudo make install

For more detail please see https://github.com/strozfriedberg/liblightgrep/blob/master/BUILD.md.

### lightgrep_wrapper

    git clone https://github.com/NPS-DEEP/lightgrep_wrapper.git
    cd lightgrep_wrapper
    ./bootstrap.sh
    mkdir build
    cd build
    ../configure
    make
    make check
    sudo make install

## Build and install as administrator

    cd be_scan
    ./bootstrap.sh
    mkdir build; cd build
    ../configure --prefix=$HOME/local/ --exec-prefix=$HOME/local CPPFLAGS=-I$HOME/local/include/ LDFLAGS=-L$HOME/local/lib
    make
    make install

The build may be checked by typing `make check`.  All tests should pass.

Currently, `make install` must be run before `make check` for Python tests to pass.

## Build and install locally
Same as installing as administrator, but do not use sudo and for `configure`, instead type `configure --prefix=$HOME/local/ --exec-prefix=$HOME/local CPPFLAGS=-I$HOME/local/include/ LDFLAGS=-L$HOME/local/lib`.

## Build and install on CentOS 6.8
Building liblightgrep on an older OS with an incompatible older C++ compiler and building as a user rather than as an administrator is a challenge.  Steps for building GCC, Boost, liblightgrep, lightgrep_wrapper, and be_scan all in your own user space on a CentOS 6.8 system are available here: https://github.com/NPS-DEEP/lightgrep_wrapper/wiki/Notes-for-building-on-CentOS-6.8.

## Tests
You may validate your **C++**, **Python**, and **Java** installation by typing `make check`.  You must type `make install` first for Python tests to pass because Python tests require packages from `PYTHONPATH`.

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