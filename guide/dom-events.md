
## DOM events

Here is a simple demo handling `input` events:

```clojure
(defn on-input []
  (fn [e dispatch! mutate!]
    (println (:value e))))

(input {:on-input (on-input)})
```

`e` is a HashMap with several entries:

```clojure
(def e
  {:type "input"
   :original-event event})
```

The details:

```clojure
(defn event->edn [event]
  (comment .log js/console "simplify event:" event)
  (-> (case (.-type event)
        "click"   {:type :click}
        "keydown" {:key-code (.-keyCode event), :type :keydown}
        "keyup"   {:key-code (.-keyCode event), :type :keyup}
        "input"   {:value (aget (.-target event) "value"), :type :input}
        "change"  {:value (aget (.-target event) "value"), :type :change}
        "focus"   {:type :focus}
        {:msg (str "Unhandled event: " (.-type event)), :type (.-type event)})
   (assoc :original-event event)))
```

Events are bound directly on the elements for simplicity and consistency. And it stops propagation when event is triggered.


### Macros

There are to macros available [`action->`](action-_) and [`mutation->`](mutation-_) as short forms of binding events:

```clojure
(div {:on-click (action-> :action data)})
(div {:on-click (mutation-> new-state)})
```

which will be expaneded as:

```clojure
(div {:on-click (fn [e d! m!] (d! :action data))})
(div {:on-click (fn [e d! m!] (m! new-state))})
```

Inside the macros you can use `%e` for `event`, which is passed during click by Respo.
