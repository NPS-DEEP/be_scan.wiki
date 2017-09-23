The `artscan.py` tool scans media image files for digital artifacts.  Here are some highlights:

* Scans recursively into compressed regions.
* Scans using multiple processors.
* Uses the *be_scan* library which uses the *lightgrep_wrapper* library which uses *liblightgrep*.
* Is written in Python.

# Setup
Be sure to set `PYTHONPATH` as described in the *be_scan* Library Setup for Python, [here](https://github.com/NPS-DEEP/be_scan/wiki/Installing-be_scan#python).  For a user setting install, also set your `PATH` variable to point to the *bin/* directory where `artscan.py` is installed, for example this might be: `export PATH=$HOME/local/bin:$PATH`.  For an administrator setting install, the *artscan.py* tool should already be visible.

# Input
Input consists of:

* The filename of a raw media image file.

Optional input consists of:

* The set of scanners to use, or all scanners by default.
* The maximum recursion depth for the forensic path, 7 by default.
* Verbosity of runtime status, no status by default.
* An optional regex file containing a list of custom regular expressions to scan for, see [[Adding Custom regex Patterns]].

# Output
Output consists of all artifacts found, formatted as follows:

    <filename><space><artifact class><space><forensic path><tab><artifact text><tab><context>

For example file `testfile` might produce an `email` artifact at offset `100` of `aaa@bbb.com` in context `                aaa@bbb.com                ` as follows:

    testfile email 100    aaa@bbb.com                       aaa@bbb.com                    

And it might produce a `zip` artifact at offset `200`, where the calculated MD5 of the uncompressed data is `8ef6ce99fa6e5bbfac040cc51c98f0a9` and the uncompressed data is `94432` bytes in size.  Note that `artscan.py` calculates the **MD5** of the uncompressed region and inserts it into the artifact record printed, along with the length of the uncompressed region.

    testfile zip 200    8ef6ce99fa6e5bbfac040cc51c98f0a9        94432

The uncompressed data may have an email artifact at offset 50 which may show up as follows:

    testfile email 200-ZIP-50    ccc@ddd.com                       ccc@ddd.com                    

# Usage
Here is the `artscan.py` usage output:

    usage: artscan.py [-h] [-e ENABLED_SCANNERS] [-d {1,2,3,4,5,6,7}] [-v {0,1,2}]
                      [-c CUSTOM_REGEX_FILE]
                      filename
    
    Scan a file for forensic artifacts using multiple processes and recursion.
    
    positional arguments:
      filename              the file to scan
    
    optional arguments:
      -h, --help            show this help message and exit
      -e ENABLED_SCANNERS, --enabled_scanners ENABLED_SCANNERS
                            enable specific scanners, default: 'email
                            uncompression custom_regex'
      -d {1,2,3,4,5,6,7}, --recursion_depth {1,2,3,4,5,6,7}
                            recursively scan into decompressed regions
      -v {0,1,2}, --verbose {0,1,2}
                            show runtime status, 0=none, 1=scan status, 2=scan
                            status plus all the bytes being scanned
      -c CUSTOM_REGEX_FILE, --custom_regex_file CUSTOM_REGEX_FILE
                            a file containing custom regular expressions to scan
                            for

# How artscan.py Works
## Highlights
Summary:

* `artscan.py` calculates media image regions and asynchronously runs processes that recursively scan their assigned region.
* Overflow bytes just beyond the assigned region are used to catch artifacts and compressed data that extend into the next region.
* You can modify `artscan.py` to skip unwanted artifacts or to customize `artifact` or `context` fields before reporting them.

## The `main` Function
The main entry of `artscan.py` works as follows:

1) Parse input including the filename to scan and the file of custom regular expressions, if provided.
1) If a custom regex file is provided: add each regex to `be_scan` via `add_custom_regex_pattern regex_pattern`.
1) Build the scan engine.  It is immutable, so it is available as a global resource for scanner processes.
1) Divide the work into pages plus some margin to catch artifacts that cross page boundaries.  Specifically, divide the work into pages of 128MiB with a 1MiB margin allowance.
1) For each page: create a future object to be run as a process on a CPU.  The future object consists of the `scan_range` function along with a tuple of parameters about the scan range, the input file, and depth and verbosity options.
1) `artscan.py` then asynchronously runs each future object, printing the artifacts returned by each future object when it completes.

## The `scan_range` function
As mentioned in the `main` function for `artscan.py`, each future object runs function `scan_range` on one range of the media image's data.  Here is the flow of the `scan_range` function:

1) Open the media image file and seek to the offset containing the range to scan, then read the range and the margin content into buffers to scan.
1) Create an empty list of `formatted_artifacts`.  Artifacts will be formatted as strings and put in this list as they are found.
1) Create a scanner instance for scanning this range.  Provide the immutable scan engine so the scanner can access the scan program to use, and provide and a fresh artifacts object so the scanner instance can have a place to put found artifacts.
1) Scan the range using `scan_stream`.
1) Scan the margin using `scan_fence_final`.  This captures artifacts that start in the range but extend into the margin.
1) Iterate over each artifact and process it:
    1) See if it is a compression artifact, specifically, *zip* or *gzip*.  If it is:
        1) Prepare an uncompressor so we can uncompress artifact data and recursively scan into it.  The uncompressor takes up lots of memory (256*1024*1024 = 256MiB) so we make it process-global and never prepare it if we do not need it.
        1) Identify the buffer region to uncompress, and uncompress it.  If it is less than 1MiB away from the end of the buffer, prepare a region with the buffer appended and uncompress that.
        1) If there is nothing to uncompress, disregard this artifact and do not report it.
        1) Since something does uncompress, we improve the artifact record so that it contains information about the uncompressed data: we put the MD5 hexdigest of the uncompressed data into the `artifact` field and we put the length of the uncompressed data in the `context` field.
        1) We disregard this artifact and do not report it if it is obviously useless.  Specifically, we skip it if its MD5 is `8da7a0b0144fc58332b03e90aaf7ba25`.
    1) Here we can check and massage artifact records for other artifact classes as we did for *zip* and *gzip*.  For example we can skip specific email addresses.  Currently, we have nothing else to prepare for, but this is where it would go if we did.
    1) Now the artifact is as we want and we want it, so we add it to our list of `formatted_artifacts`.
    1) If the artifact generated uncompressed data and we want recursion then we call the `recurse` function to process the uncompressed buffer.  Parameters for `recurse` are the uncompressed buffer, the forensic path prefix leading up to the uncompressed buffer, the recursion depth which is one, the uncompressor in case it might be used agin, a reference to `formatted_artifacts` so that the `recurse` function can store artifacts that it finds, `max_depth` to protect `recurse` from recursive compression bombs, and `verbose` so that `recurse` can know how much runtime status to emit.
1) Now all artifacts are processed and all recursion has completed, so we return the pickled list of formatted artifacts back to the main program.

## The `recurse` Function
As mentioned in the `scan_range` function, above, the `recurse` function scans uncompressed data and, if it finds compressed data, recursively calls `recurse` with the next, deeper, forensic path prefix.  Here is the flow of the `recurse` function:

1) Open a scanner just for this buffer containing this uncompressed region.  Scanner objects are lightweight, they are basically structures with pointers, so it is cheap to have them come and go.
1) Scan the buffer using `scan_final` to scan and finalize scanning at the same time.  This is simpler than is done in `scan_range` which scans into overflow space.
1) For each artifact found:
    1) If the artifact is a compression artifact then uncompress its region, prepare it, and maybe skip it, as is done for `scan_range`.
    1) Add the artifact to `formatted_artifacts`.
    1) If the artifact is a compression artifact and recursion has not reached maximum depth: calculate the next recursion prefix and recurse to the `recurse` function providing the newly uncompressed buffer, the next recursion prefix, and the next recursion depth value.
