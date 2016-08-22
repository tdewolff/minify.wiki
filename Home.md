## Bugs found by go-fuzz
#### HTML
- [4e4d04b](https://github.com/tdewolff/minify/commit/4e4d04b4a742426af928d34a32058a3a8446b8c9): attr index buffer still used old indices

#### HTML & XML
- [b4161f8](https://github.com/tdewolff/parse/commit/b4161f8bb223ffca0a433837ae699ec01144848b) + [5bc9130](https://github.com/tdewolff/parse/commit/5bc9130ece7cbeac376105bc018915ecaa4754cc): invalid attribute values gave out-of-bounds
- [6c59df6](https://github.com/tdewolff/minify/commit/338bac4b6c17d2c1366f634f609108c4d9b5bd67) + [338bac4](https://github.com/tdewolff/minify/commit/6c59df6bd8ba628fd4c5ac1b5b64ca4f394cc3b7) + [0656cb4](https://github.com/tdewolff/minify/commit/0656cb4b386d411592bb952b9214de58ff53dde3) + [f558b7f](https://github.com/tdewolff/minify/commit/f558b7f925eb7605d1e2fe1790b9d7ada3b6fd4c) + [bdad3ed](https://github.com/tdewolff/minify/commit/bdad3edcf963863ea368145e6adafc60f7465e2f) + [1795b03](https://github.com/tdewolff/minify/commit/1795b030ee3021bba227d2ee6e9fcacdfa2eddf5): early ending end tag

#### XML
- [f12c64b](https://github.com/tdewolff/parse/commit/f12c64b44b36df7857a80bda489edc1a6aef0b43): early ending CDATA

#### CSS
- [ebea09e](https://github.com/tdewolff/minify/commit/ebea09ee3fa4f6219b7f6228f27cf7e9c5c5f719): early string ending for font-family
- [240df9d](https://github.com/tdewolff/minify/commit/240df9df7f9fb10b108e0d22160ed9a69cb1f802): early string ending for selectors
- [1490291](https://github.com/tdewolff/parse/commit/149029188a16bcc6b7dfda9ac07f7f4b99bd96c2): unexpected string endings
- [0155128](https://github.com/tdewolff/minify/commit/015512800dcebf0716341f6cc7cd4bcb27c048e9): non-delim character for !important
- [e0bf2d7](https://github.com/tdewolff/parse/commit/e0bf2d7ab6342591de2e27c75ef3a1fee3a81ba1): zero length vendor at rules

#### SVG
- [d9bc3b7](https://github.com/tdewolff/minify/commit/d9bc3b776654fb1a8869a661422d858448d5f4f3): large negative exponents not always give minification

#### JS
- [ee06aca](https://github.com/tdewolff/minify/commit/ee06acaea11424344846f0d80c26bc0c0eeb0d6a): unexpected EOF in template string

## Possible performance improvements
Try reducing bounds checking where possible due to compiler improvements

Remove the assert dependency in the test packages of parse

Determine HTML attribute quotes in the parser to reduce redundant work

## Possible minification techniques
Minify HTML inside IE if-comments [#47](https://github.com/tdewolff/minify/issues/47), if-comments are already non-spec, so I'm hesitant

Convert units of numbers in CSS and SVG [#33](https://github.com/tdewolff/minify/issues/33), from pt/in/cm/mm to px for example, this might be imprecise and costly

Rewrite HTML entities in text [#11](https://github.com/tdewolff/minify/issues/11), this might be very costly with little result