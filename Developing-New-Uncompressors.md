Uncompressors uncompress data that has been compressed or encoded.  For example *be_scan* provides *zip* and *gzip* uncompressors.  This page describes what is necessary to develop new uncompressors. There are two parts to uncompressors:

* The scanner part, in file [scan_uncompression.cpp](https://github.com/NPS-DEEP/be_scan/blob/master/src/scan_uncompression.cpp) which simply contains regex patterns for finding probable compression regions such as *zip* data.  Please see [[Developing New Scanners]] for this.
* Uncompression, which is the topic of this page.

If you like, you may request that uncompressors you develop be merged into *be_scan*.

# Working with the Uncompressor `uncompressor_t`
As described in [[Using the be_scan API]], the uncompressor manages uncompression.  The uncompressor maintains a large scratch buffer.  Uncompressors are not threadsafe, so you may want one per thread.  You will add code in `uncompressor.uncompress` to see if data matches the pattern for your uncompressor, and, if it does, to call your uncompressor.

# Working with Uncompressed data `uncompressed_t`
You will return uncompressed data and status of success in structure `uncompressed_t`,
Uncompressed data`uncompressed_t` data structure as output, which contains the uncompressed data and status of success, ref. [[Using the be_scan API]].  Status will be "" unless there is an uncompression error, which your particular uncompressor can generate or it can be generated if memory for your buffer cannot be allocated.

# Creating `uncompress_<your uncompressor>.cpp`
Write your uncompress function.  Here is the general form:

    uncompressed_t uncompress_<your uncompressor>(const unsigned char* const in_buf,
                                                  const size_t in_size,
                                                  const size_t in_offset,
                                                  unsigned char* const scratch_buf,
                                                  const size_t scratch_buf_size)

It takes the following input:

* A input buffer, input buffer size, and input buffer offset to where the compressed data is.
* A scratch buffer and scratch buffer size that your uncompressor can use while uncompressing.

It provides a `uncompressed_t` data structure as output, which contains the uncompressed data and status of success or "" if no error.

# Modifying `uncompressors.hpp`

* Add your `uncompress_<your uncompressor>` function to this header file.

# Modifying `uncompressor.cpp`
Add a conditional to recognize the pattern for your type of compressed content and call your `uncompress_<your uncompressor>` if it matches.

Here is the code for recognizing *zip* content:

    // zip
    if (buffer_offset + 30 < buffer_size &&
        buffer[buffer_offset+0]==0x50 && buffer[buffer_offset+1]==0x4B &&
        buffer[buffer_offset+2]==0x03 && buffer[buffer_offset+3]==0x04) {

      return uncompress_zip(buffer, buffer_size, buffer_offset,
                            scratch_buffer, max_uncompressed_size);
    }

# Modifying `src/makefile.am`
Add your new `uncompress_<your uncompressor>.cpp` filename to the list of files that contain code that goes into the *be_scan* library.
