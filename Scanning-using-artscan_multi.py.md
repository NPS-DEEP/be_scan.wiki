`artscan_multi.py` is an artifact scanner tool that uses *be_scan*, recursion down Forensic Paths, and multiple processors to scan for forensic artifacts in media images.

# Input
Input takes the filename of a raw media image.  Optional parameters control the set of selected scanners, the recursion depth, and output verbosity.

# Output
Output consists of all artifacts found, formatted as follows:

    <filename><space><artifact class><space><forensic path><tab><artifact text><tab><context>

For example file `testfile` might produce an `email` artifact at offset `100` of `aaa@bbb.com` in context `                aaa@bbb.com                ` as follows:

    testfile email 100    aaa@bbb.com                       aaa@bbb.com                    

And it might produce a `zip` artifact at offset `200`, where the calculated MD5 of the uncompressed data is `8ef6ce99fa6e5bbfac040cc51c98f0a9` and the uncompressed data is `94432` bytes in size.  Note that `artscan_multi.py` calculates the **MD5** of the uncompressed region and inserts it into the artifact record printed, along with the length of the uncompressed region.

    testfile zip 200    8ef6ce99fa6e5bbfac040cc51c98f0a9        94432

The uncompressed data may have an email artifact at offset 50 which may show up as follows:

    testfile email 200-ZIP-50    ccc@ddd.com                       ccc@ddd.com                    

# Usage
Here is the `artscan_multi.py` usage output:

    usage: artscan_multi.py [-h] [-e ENABLED_SCANNERS] [-d {1,2,3,4,5,6,7}]
                            [-v {0,1,2}]
                            filename
    
    Scan a file for forensic artifacts, multiple processes.
    
    positional arguments:
      filename              file to scan
    
    optional arguments:
      -h, --help            show this help message and exit
      -e ENABLED_SCANNERS, --enabled_scanners ENABLED_SCANNERS
                            enable specific scanners, default: 'email
                            uncompression'
      -d {1,2,3,4,5,6,7}, --recursion_depth {1,2,3,4,5,6,7}
                            recursively scan into decompressed regions
      -v {0,1,2}, --verbose {0,1,2}
                            show runtime status, 0=none, 1=scan status, 2=scan
                            status plus all the bytes being scanned