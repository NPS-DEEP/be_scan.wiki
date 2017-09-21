The `custom_regex` scanner allows you to scan for your own regex patterns.  Add as many custom regex patterns as you like by calling this interface before creating your scan engine:

    add_custom_regex_pattern(pattern)

where `custom_regex` is a regex pattern.  Internally, *be_scan* uses *liblightgrep* which requires syntax that is very similar to standard regex syntax.  Here are some links to *lightgrep* and its regex syntax:

* Lightgrep Cheat Sheet: http://strozfriedberg.github.io/liblightgrep/resources/LightgrepSyntaxCheatSheet.pdf
* Lightgrep syntax and other info: http://strozfriedberg.github.io/liblightgrep
* The liblightgrep epository: https://github.com/LightboxTech/liblightgrep

The `custom_regex` scanner will search for your custom patterns using both "UTF-8" and "UTF-16LE" character encoding formats.

To maintain good performance, please avoid the unbounded `S*` repetition operator in your regular expressions because really long matches cause slow performance.  Please instead use the bounded `S{n,m}` repetition operator.

To help keep the *be_scan* API clean, *be_scan* does not provide a regex clear option and *be_scan* does not make sure that you add all your custom regex expressions before creating your scan engine.  Also note that if the same regex is entered more than once, it will be accepted once.