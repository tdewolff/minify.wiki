Short-term roadmap for minify and parse:

* ~~Improve the CSS parser to implement the same technique as HTML/JSON does (ie. a lightweight parser)~~
* Implement the XML parser and minifier according to the specs
* ~~Optimize and test JSON minification~~
* ~~Optimize and test XML minification~~
* Optimize and test CSS minification
* Test with go-fuzz from dvyukov
* Implement SVG minifier using http://www.petercollingridge.co.uk/blog/svg-optimiser and https://github.com/svg/svgo
* Implement a JS lightweight parser
* Implement a JS minifier with local variable renaming
* Handle XHTML documents?
* Implement SQL parser and minifier??
* Implement 'beautify' to reverse 'minify'??