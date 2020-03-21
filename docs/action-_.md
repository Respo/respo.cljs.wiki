## `respo.core/action->` (Removed)

> Removed in `0.12.x`.

`action->` is created for the purpose of reducing code size dispatching actions:

```bash
(div {:on-click (action-> :add-task {:text "new task"})})
```

which would be expanded to:

```clojure
(div {:on-click (fn [event dispatch! mutate!]
                  (dspatch! :add-task {:text "new task"}))})
```

Inside the expression, you may use `%e` variable which is `event`.

The implementations is like:

```clojure
(defmacro action-> [op op-data]
  `(fn [~'%e d!# m!#]
    (d!# ~op ~op-data)))
```
