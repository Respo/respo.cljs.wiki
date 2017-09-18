
### Hiccup-style Syntax

To make it easier to code DOM tree, a simplified Hiccup syntax is supported.
You may write code like this:

```clojure
(defn on-click [e d! m!]
  (js/alert "Clicked!"))

(defcomp comp-piece []
  [:div {:on {:click on-click}}
    [:span "Click to alert!"]])

(defcomp comp-container [store]
  (let [states (:states store)
        state (:data states)]
    [:div.app-container
      [:header.app-header "This is header"]
      ; need to use parantheses for components
      (comp-piece)
      "Hiccup DSL demo"]))
```

Notice that for components, you have to use parentheses.

Respo supports `(div)` as a Macro and `[:div]` in a Vector in the meanwhile,
which makes it complicated and prunes to errors. Becare about edge cases!
Also remmember that transforming Hiccup syntax with function is slightly slower compared to Macros.
