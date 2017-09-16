
`defcomp`
----

By default, to create a component:

```clojure
(def comp-demo
  (create-comp :demo
    (fn [content]
      (fn [*cursor*]
        (div
          {:class-name "demo-container"
           :style {:color :red}}
          (comp-text content nil))))))
```

With `defcomp` it's much shorter:

```clojure
(defcomp comp-demo [content]
  (div
    {:class-name "demo-container"
     :style {:color :red}}
    (comp-text content nil)))
```

`defcomp` is a Macro:

https://github.com/Respo/respo/blob/master/polyfill/respo/macros.cljc
