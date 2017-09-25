The `custom_regex` scanner allows you to scan for your own regex patterns.

Internally, *be_scan* uses *liblightgrep* which requires syntax that is very similar to standard regex syntax.  Here are some links to *lightgrep* and its regex syntax:

* Lightgrep Cheat Sheet: http://strozfriedberg.github.io/liblightgrep/resources/LightgrepSyntaxCheatSheet.pdf
* Lightgrep syntax and other info: http://strozfriedberg.github.io/liblightgrep
* The liblightgrep repository: https://github.com/LightboxTech/liblightgrep

The `custom_regex` scanner is configured to search for your custom patterns using both "UTF-8" and "UTF-16LE" character encoding formats and to be case-insensitive.

To maintain good performance, please avoid the unbounded `S*` repetition operator in your regular expressions because really long matches cause slow performance.  Please instead use the bounded `S{n,m}` repetition operator.

If the same regex is entered more than once, it will be accepted once.

# artscan.py Users
If you are using *be_scan* through the `artscan.py` tool, Create your custom regex file with one regular expression per line.

# *be_scan* API users
If you are calling the *be_scan* library from your code, add as many custom regex patterns as you like by calling this interface before creating your scan engine:

    add_custom_regex_pattern(pattern)

where `pattern` is a regex pattern.  

Clearing your regex patterns or adding to them after you build your scan engine will not affect your scanners.  The scanner program is set when you build your scan engine.