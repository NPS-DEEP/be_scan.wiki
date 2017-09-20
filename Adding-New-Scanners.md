This page describes what is necessary to add new scanners.  For examples, please see source for the existing `email` and `uncompression` scanners.  We recommend that you clone *be_scan* and add your scanner.  If you like, you may request that your scanner be merged into *be_scan*.

# Using `scanner_data_t`
The `scanner_data_t` structure gets passed to your regex handler.  It contains all the information your handler needs to create complete `artifact_t` artifacts:

* `artifacts_t` contains the artifacts FIFO queue that you will `put` `artifact_t` artifacts onto.
* `stream_name` contains the name of the stream provided via `scanner.scan_setup`.
* `stream_offset` contains the stream offset to the buffer provided by the scanner's scan operation.
* `recursion_prefix` contains any recursion prefix provided via `scanner.scan_setup`.
* `buffer` contains the buffer being scanned.  You may pass it along with `previous_buffer` to `lw::read_buffer` to obtain artifact bytes and context bytes.
* `previous_buffer` contains any amount of the previous buffer adjoining `buffer` so that you may pass it along with `previous_buffer` to `lw::read_buffer` to obtain artifact bytes and context bytes.

# Creating `scan_<your scanner>.cpp`

* Please use a unique namespace for your scanner to keep it well separated from other scanners.
* Write your regular expression callback function handlers, one per regex, or one handler if your expressions can use the same handler.  The general form is:

      void your_regex_handler(const uint64_t start, const uint64_t size,
                              void* scanner_data_t);

  where `start` and `size` are the offset and length of the artifact matched, and `*scanner_data_t` points to your scanner data.

* Write a function for adding your regular expressions to the scanner program.  The general form is:

      std::string add_your_regex(lw::lw_scanner_program_t& lw_scanner_program);

  where `lw_scanner_program` is the the scanner program you will add your regular expressions and handlers to.  This function will call `lw_scanner_program.add_regex` for each regex you want to add.  For `add_regex` syntax, please see https://github.com/NPS-DEEP/lightgrep_wrapper/wiki/lightgrep_wrapper-API.  Basically, it includes the regex, the regex character encoding, control flags, and the callback function pointer.

For examples of existing scanners please see [scan_email.cpp](https://github.com/NPS-DEEP/be_scan/blob/master/src/scan_email.cpp) for the *email* scanner or [scan_uncompression.cpp](https://github.com/NPS-DEEP/be_scan/blob/master/src/scan_uncompression.cpp) for the *uncompression* scanner.

# Modifying `scanners.hpp`
* Add your `your_regex_handler` functions and your `add_your_regex` function headers into `scanners.hpp` using your namespace.

# Modifying `scanners.cpp`
* Add your scanner name to the list of available scanners in the `available_scanners` variable.
* Add the call to your `add_your_regex` function.  Make its invocation conditional on whether the user requested your scanner.

# Modifying `src/makefile.am`
Add your new `scan_<your scanner>.cpp` filename to the list of files that contain code that goes into the *be_scan* library.