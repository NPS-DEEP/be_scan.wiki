Use *be_scan* to scan streams of data for digital forensic artifacts.  Use **C++**, **Python**, or **Java** to create scanners and scan buffers of data.  The C++ header file is available at https://github.com/NPS-DEEP/be_scan/blob/master/src/be_scan.hpp.  Usage varies slightly by language.  Example usage is available here:

* C++: https://github.com/NPS-DEEP/be_scan/blob/master/test/basic_tests.cpp
* Python: https://github.com/NPS-DEEP/be_scan/blob/master/python_bindings/artscan_multi.py
* Java: https://github.com/NPS-DEEP/be_scan/blob/master/java_bindings/Tests.java

This section describes all interfaces using a pseudocode syntax.
# General Support
Obtain the *be_scan* version and the list of available scanners.

* `version = version()`

  Get the version of *be_scan*

* `all_scanners = available_scanners()`

  Get the list of available scanners.

# Scan Engine
Obtain a scan engine configured with your set of requested scanners.  It can be used by scanners.

* `scan_engine = scan_engine_t(requested_scanners)`

  Get a regex scan engine that scans for your list of requested scanners.

* `status = scan_engine.status`

  Poll the working status of the scan engine, "" if valid else error message.

# Artifact
Artifacts are returned as type `artifact_t`.  Access the following members:

* `artifact_class` indicates the artifact type, for example `email` or `zip`.
* `stream_name` contains the stream name supplied to the scanner when the scan was invoked.
* `recursion_prefix` contains any forensic path recursion prefix, or "" on no prefix.
* `offset` is the stream offset as supplied to the scanner when the scan was invoked.
* `artifact` is the text returned for the found artifact.
* `context` is context information returned for the found artifact.

The following interface is available

* `blank`

  Returns true if the artifact is completely blank.

# Artifacts
Artifacts is a threadsafe FIFO queue of found artifacts.  Scanners use the `put()` method to enqueue artifacts.  Use these interfaces:

* `artifact = get()`

  Get an artifact from the queue.

* `bool empty()`

  True when the Artifacts queue is empty.

# Scanner
Get a scanner to use for scanning.  Supply the scan engine containing your regex scan program and supply the Artifacts queue you would like found artifacts to go into.

* `scanner = scanner_t(scan_engine_t, artifacts_t)`

  Get a scanner given your scan engine to use and your artifacts queue to put found artifacts into.

* `scan_setup(stream_name, recursion_prefix)`

  Set up the stream name and recursion prefix values so that they may be placed into `artifact_t` data for found artifacts.  The stream name is typically the filename of a media image.  The recursion prefix typically contains forensic path prefix text for artifacts obtained in uncompressed data extracted from the stream.

* `scan_stream(stream_offset, previous_bytes, bytes)`

  Scan bytes from the `stream_offset` offset provided.  Provide `previous_bytes` so that artifact text can be captured for artifacts that start in the previous buffer of the stream.  `previous_bytes` only needs to contain a few hundred bytes at most, just enough to capture your longest possible artifact.  `bytes` will be scanned.  Artifacts that start in `bytes` but are not concluded are not forwarded.

* `scan_final(stream_offset, previous_bytes, bytes)`

  Like `scan_stream`, but the scan will be finalized, captur