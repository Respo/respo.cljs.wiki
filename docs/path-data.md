
## `respo.util.format/path-data`

Designed for SVG [`<path d="X">`](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths), which represents paths with commands:

```clojure
(path-data :M 0 0)
; "M0,0"
(path-data :M 0 0 :L 4 4)
; "M0,0 L4,4"
(path-data :M 0 0 :Z)
; "M0,0 Z"
(path-data :M 20 20 :c 4 4 4 4 4 4)
; "M20,20 c4,4,4,4,4,4"
(path-data :M 0 0 :A 1 2 3 4 5 6 7)
; "M0,0 A1,2,3,4,5,6,7"
```
