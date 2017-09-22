Welcome to the **be_scan** wiki!

*be_scan* is a scanner library for finding **forensic artifacts** in data.  Here are some features:

* The *be_scan* library decouples heavyweight compute-intensive scanning from artifact management, allowing you to handle artifacts your own way using **Python** or **Java**.
* *be_scan* finds *classes* of artifacts such as *email* addresses.
* *be_scan* is written in C++ and uses scanners adapted from scanners in *bulk_extractor*.
* The *be_scan* library offers **C++**, **Python**, and **Java** interfaces.
* *be_scan* supports **decompression** such as zip decompression.
* *be_scan* uses the simplified [**NPS-DEEP lightgrep_wrapper**](https://github.com/NPS-DEEP/lightgrep_wrapper) library, so adding new scanners or porting scanners from **bulk_extractor** is straightforward.
* *be_scan* includes the `artscan.py` artifact scanner tool.

Currently, *be_scan* contains an **email** scanner and **zip** and **gzip** decompression scanners.

**Multiple Processors**:
*be_scan* works well in a system with **multiple processors** because scanners run concurrently.  For example **Python** tool [artscan.py](https://github.com/NPS-DEEP/be_scan/blob/master/python_bindings/artscan.py) uses *be_scan* to recursively scan a media image file using multiple processors to find artifacts.  For instructions on using this tool, please see [[Scanning using artscan.py]].

**Map/Reduce**:
*be_scan* works well in a compute cluster where media images are in a distributed file system such as **HDFS**.  For example a **Java**-based scanner using *be_scan* with **Spark** and **Hadoop** on a compute cluster is available here: [*spark_be_scan*](https://github.com/NPS-DEEP/spark_be_scan).

# Quick Links
* [[Installing be_scan]]
* [[Scanning using artscan.py]]
* [[Adding Custom regex Patterns]]
* [[Using the be_scan API]]
* Developers: [[Developing New Scanners]], [[Developing new Uncompressors]]
* [[License]]

## *be_scan* Tools
*be_scan* provides the following tools:

* *artscan.py* -- Scan a file for artifacts, recursively scanning into uncompressed zip and gzip regions.
* *artscan.py* -- Same as *artscan.py* but with multiple concurrent processes for improved performance.

To install these tools, please perform the *be_scan* library setup for Python, described above, and also please set your `PATH` variable to point to the *bin/* directory where it is installed.  For a user setting install, this might be: `export PATH=$HOME/local/bin:$PATH`.  For an administrator setting install, the *artscan.py* tool should already be visible.