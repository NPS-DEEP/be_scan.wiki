This page describes what is necessary to add new uncompressors. There are two parts to uncompressors:

* The scanner part in file [scan_uncompression.cpp](https://github.com/NPS-DEEP/be_scan/blob/master/src/scan_uncompression.cpp) which simply contains regex patterns for probable compression regions such as zip data, see [[Adding New Scanners]] for this.
* The uncompression details, which is the topic of this page.

