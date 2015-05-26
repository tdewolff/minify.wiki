### Roadmap
Short-term roadmap for minify and parse:

* ~~Improve CSS parser to implement the same technique as HTML/JSON does (ie. a lightweight parser)~~
* ~~Implement XML parser and minifier according to the specs~~
* ~~Optimize and test JSON minification~~
* ~~Optimize and test XML minification~~
* ~~Optimize and test CSS minification~~
* Expand SVG minifier using https://github.com/svg/svgo
* ~~Test with https://github.com/dvyukov/go-fuzz~~
* Implement JS lightweight parser
* Implement JS minifier with local variable renaming

Maybe but probably not:

* Handle XHTML documents
* Implement SQL parser and minifier
* Implement 'beautify' to reverse 'minify'
* Implement source maps for JS for example

### Bugs found by go-fuzz
* HTML [4e4d04b](https://github.com/tdewolff/minify/commit/4e4d04b4a742426af928d34a32058a3a8446b8c9)
* HTML & XML [b4161f8](https://github.com/tdewolff/parse/commit/b4161f8bb223ffca0a433837ae699ec01144848b) [5bc9130](https://github.com/tdewolff/parse/commit/5bc9130ece7cbeac376105bc018915ecaa4754cc)
* CSS [ebea09e](https://github.com/tdewolff/minify/commit/ebea09ee3fa4f6219b7f6228f27cf7e9c5c5f719) [240df9d](https://github.com/tdewolff/minify/commit/240df9df7f9fb10b108e0d22160ed9a69cb1f802) [1490291](https://github.com/tdewolff/parse/commit/149029188a16bcc6b7dfda9ac07f7f4b99bd96c2) [0155128](https://github.com/tdewolff/minify/commit/015512800dcebf0716341f6cc7cd4bcb27c048e9) [e0bf2d7](https://github.com/tdewolff/parse/commit/e0bf2d7ab6342591de2e27c75ef3a1fee3a81ba1)
* SVG [d9bc3b7](https://github.com/tdewolff/minify/commit/d9bc3b776654fb1a8869a661422d858448d5f4f3)