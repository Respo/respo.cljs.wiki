## `respo.core/mutation->` (Removed)

> Removed in `0.12.x`.

`mutation->` is created for the purpose of reducing code size in mutating states:

```bash
(div {:on-click (mutation-> (assoc state :text "new text")})
```

which would be expanded to:

```clojure
(div {:on-click (fn [event dispatch! mutate!]
                  (mutate! (assoc state :text "new-text")))})
```

Inside the expression, you may use `%e` variable which is `event`.

The implementations is like:

```clojure
(defmacro mutation-> [state]
  `(fn [~'%e d!# m!#]
    (m!# ~state)))
```
