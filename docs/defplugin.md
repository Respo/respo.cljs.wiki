## `defplugin`

A hooks plugin is like a function, it encapsulate certain logics and UIs into a plugin and can be reused among components. For example:

```clojure
(defplugin use-modal [states options]
 (let [cursor (:cursor states), state (or (:data states) {:show? false})]
   {:ui (comp-modal options (:show? state) (fn [d!] (d! cursor (assoc state :show? false)))),
    :show (fn [d!] (d! cursor (assoc state :show? true))),
    :close (fn [d!] (d! cursor (assoc state :show? true)))}))
```

In using the plugin, states is also supported:

```clojure
(let [the-model (use-modal (>> states :state-key) {:title "DEMO"})])

(:ui the-model) ; gets virtual DOM

((:show the-model) d!) ; operates states inside plugin
```

You may find this pattern highly inspired by React Hooks.

In implementation, it can be just a function since Respo abstracted states into pure data.
By using the macro `defplugin`, it added caching with [memof](https://github.com/Cumulo/memof) and improves performances.
