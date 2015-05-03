Short-term roadmap for minify and parse:

* ~~Improve the CSS parser to implement the same technique as HTML/JSON does (ie. a lightweight parser)~~
* Implement the XML parser and minifier according to the specs
* Implement SVG minifier using https://github.com/svg/svgo
* ~~Optimize and test JSON minification~~
* ~~Optimize and test XML minification~~
* Optimize and test CSS minification
* Test with https://github.com/dvyukov/go-fuzz
* Implement a JS lightweight parser
* Implement a JS minifier with local variable renaming

Maybe but probably not:

* Handle XHTML documents
* Implement SQL parser and minifier
* Implement 'beautify' to reverse 'minify'