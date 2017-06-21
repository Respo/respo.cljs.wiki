
`<>`
----

This macro expands

```clojure
(<> span text style)
```

into

```clojure
(span {:inner-text text, :style style})
```
