
## DOM elements

An element is defined with [`create-element`](/docs/create-element.html) like:

```clojure
(defmacro a [props & children]
  `(create-element :a ~props ~@children))
```

And an element created like:

```clojure

(defn on-keydown [cursor] (fn [e dispatch!]))

(input
  {:placeholder "Pick a name, and hit Enter"
   :event {:keydown (on-keydown cursor)}
   :style {:line-height 2
           :width "100%"}})
```

might be rendered to an element with events bound:

```xml
<input placeholder="Pick a name, and hit Enter"
       style="line-height:2;width:100%;">
```

Some of the frequently used elements are defined in `respo.alias`:

```clojure
`(a body br button canvas code div footer
  h1 h2 head header html hr img input li link
  option p pre script section select span style textarea title
  ul)
```

Some are not, but you can create them very quickly with [`create-element`](create-element).

Since `meta` is a Clojure function, `meta'` is used.
