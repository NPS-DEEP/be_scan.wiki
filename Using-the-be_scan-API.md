The *be_scan* API provides interfaces for creating a scan engine, for scanning buffers of data, for uncompressing regions of data, and for managing found artifacts.  The *be_scan* API is available in **C++**, **Python**, and **Java**.  The C++ header file is available at https://github.com/NPS-DEEP/be_scan/blob/master/src/be_scan.hpp.  Usage varies slightly by language.  Example usage by language is available here:

* C++: https://github.com/NPS-DEEP/be_scan/blob/master/test/basic_tests.cpp
* Python: https://github.com/NPS-DEEP/be_scan/blob/master/python_bindings/artscan_multi.py
* Java: https://github.com/NPS-DEEP/be_scan/blob/master/java_bindings/Tests.java

The basic work flow for using the *be_scan* API is:
* Add any custom regular expressions you may want.
* Build your scanner engine.
* Allocate your artifacts queue.
* Read data, scan it, and consume found artifacts.
* For compression artifacts, use the uncompressor to obtain uncompressed buffers to scan.

The remaining sections describe the *be_scan* API interfaces.

# General Support
Obtain the *be_scan* version and the list of available scanners:

* `version = version()`

  Get the version of *be_scan*.

* `all_scanners = available_scanners()`

  Get the list of available scanners.

* `escaped_string = escape(unescaped_string)`

  Use this to escape artifact text containing unprintable ASCII.

* `add_custom_regex_pattern(pattern)`

  Call this repeatedly to add your own custom patterns to scan for, see [[Adding Custom regex Patterns]].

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

The following interfaces are available:

* `is_blank = artifact.blank()`

  Returns true if the artifact is completely blank.

* `formatted_artifact = artifact.to_string()`

  Returns the artifact as formatted escaped text in the form `<stream filename><space><artifact class><space><path><tab><escaped artifact><tab><escaped context>`.

# Artifacts
Artifacts is a threadsafe FIFO queue of found artifacts.  Scanners use the `put()` method to enqueue artifacts.  Use these interfaces to consume artifacts:

* `artifact = artifacts.get()`

  Get an artifact from the queue.

* `is_empty = artifacts.empty()`

  True when the Artifacts queue is empty.

# Scanner
Get a scanner to use for scanning.  Supply the scan engine containing your regex scan program and supply the Artifacts queue that you would like found artifacts to go into.

* `scanner = scanner_t(scan_engine_t, artifacts_t)`

  Get a scanner given your scan engine to use and your artifacts queue to put found artifacts into.

* `scan_setup(stream_name, recursion_prefix)`

  Set up the stream name and recursion prefix values so that they may be placed into `artifact_t` data for found artifacts.  The stream name is typically the filename of a media image.  The recursion prefix typically contains forensic path prefix text for artifacts obtained in uncompressed data extracted from the stream.

* `scan_stream(stream_offset, previous_bytes, bytes)`

  Scan bytes from the `stream_offset` offset provided.  Provide `previous_bytes` so that artifact text can be captured for artifacts that start in the previous buffer of the stream.  `previous_bytes` only needs to contain a few hundred bytes at most, just enough to capture your longest possible artifact.  `bytes` will be scanned.  Artifacts that start in `bytes` but are not captured until they are concluded in the next part of the stream or are concluded as the final bytes of the stream via `scan_final` or `scan_fence_final`.

* `scan_final(stream_offset, previous_bytes, bytes)`

  Like `scan_stream`, but the scan will be finalized at the end of the `bytes` buffer, concluding and capturing any started artifacts.

* `scan_fence_final(stream_offset, previous_bytes, bytes)`

  Like `scan_stream`, but artifacts started in `previous_bytes` that may extend into `bytes` will be captured.  Artifacts that start in `bytes` are on the other side of the fence and are not captured.

# Uncompressed
The uncompressor returns data of type `uncompressed_t` as follows:

* `buffer` contains the bytes of uncompressed content, which can be of size zero if the uncompressor could not uncompress anything.
* `status` contains "" or error text from the uncompressor indicating why the uncompress request failed.

# Uncompressor
Use an uncompressor object to uncompress content from within a buffer.  Because megabytes can be returned by uncompression, the uncompressor object keeps a large internal scratch buffer.  During scanning, try to keep uncompressor objects persistent.  They are not threadsafe, so keep one open per thread.

* `uncompressor = uncompressor_t()`

  Create your uncompressor object.  Internally, it will maintain a large internal scratch buffer.

* `uncompressed = uncompressor.uncompress(buffer, buffer_offset)`

  Uncompress content at location `buffer_offset` within buffer `buffer` and return a `uncompressed_t` object containing a buffer of uncompressed content and status indicating whether the uncompress operation was successful.

* `uncompressor.close()`
  Close uncompressor resources by deallocating the internal scratch buffer.  It is fine to let the destructor do this.  Java users may want to use this in an effort to free resources before waiting for the garbage collector to free it.