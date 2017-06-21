
## `div`

Here's how you use `div` macro to create a tree of `<div>`s:

```clojure
(div {:class-name "example"
      :style {}
      :event {}}
  (div {})
  (div {}))
```

Its first argument is a HashMap consists of `:style` `:event` and other properties. For property like `el.lassName`, you write in `:class-name`.

Find more in [DOM elements](/guide/dom-elements.html).
