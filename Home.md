Welcome to the **be_scan** wiki!

*be_scan* is a scanner library for scanning for digital forensic artifacts.  It does the heavy work of scanning and returning found artifacts.  It does not read files or store found artifacts.  Use *be_scan* to scan what you like and consume found artifacts as you like using *be_scan*'s **Python** or **Java** language bindings.

In addition to scanning, *be_scan* includes uncompression interfaces, enabling recursive scanning capability.

We offer scanner tool `artscan.py` which scans a media image file and produces formatted output.  **Python** reads the media image, provides multiple processor support, and collects the artifacts.  The **be_scan library** performs the scanning and uncompression.

We recommend *be_scan* for:

* Embedded applications.
* Big-data processing.
* Your own custom needs.
* Or use it through the `artscan.py` tool.

# Highlights

* The **be_scan Library API** provides simple interfaces for **scanning** and **uncompressing** data and for accepting **custom regular expression patterns**.  These interfaces are available in **C++**, **Python**, and **Java**.
* The **Artifact Scanner tool** `artscan.py` provides easy media image scanning.  It includes recursive decompression and uses multiple processors.
* *be_scan* is written in C++ and uses scanners adapted from scanners in [bulk_extractor](https://github.com/simsong/bulk_extractor/wiki).
* At the bottom, *be_scan* uses [liblightgrep](http://strozfriedberg.github.io/liblightgrep/).  On top of *liblightgrep*, *be_scan* uses the simplified [NPS-DEEP lightgrep_wrapper](https://github.com/NPS-DEEP/lightgrep_wrapper) library, so adding new scanners or porting scanners from **bulk_extractor** is straightforward.
Currently, *be_scan* contains an **email** scanner and **zip** and **gzip** decompression scanners.

# Motivation
*be_scan* was created in order to offer a simple, modular API for scanning for digital forensic artifacts and for working with these artifacts in a big-data context:

* *be_scan* works well in a system with **multiple processors** because it works with discrete buffers and buffer streams.  For example **Python** tool [artscan.py](https://github.com/NPS-DEEP/be_scan/blob/master/python_bindings/artscan.py) uses *be_scan* to recursively scan a media image file using multiple processors to find artifacts.  For instructions on using this tool, please see [[Scanning using artscan.py]].
* *be_scan* works well in a compute cluster where media images are in a distributed file system such as **HDFS**.  For example a **Java**-based scanner using *be_scan* with **Spark** and **Hadoop** on a compute cluster is available here: [*spark_be_scan*](https://github.com/NPS-DEEP/spark_be_scan).

# Quick Links
* [[Installing be_scan]]
* [[Scanning using artscan.py]]
* [[Adding Custom regex Patterns]]
* [[Using the be_scan API]]
* [[Developing New Scanners]]
* [[Developing new Uncompressors]]
* [[License]]
