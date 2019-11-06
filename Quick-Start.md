> Newer version at [Beginner Guide](https://github.com/Respo/respo/wiki/Beginner-Guide)

Want to explore by yourself?

* Minimal App https://github.com/Respo/minimal-respo
* Examples https://github.com/Respo/respo-examples

### What is Respo?

Respo is a virtual DOM library like React, built with ClojureScript to embrace functional programming.

### Before start

Besides experiences on Web apps, you also need to know:

* Clojure
* ClojureScript http://clojurescript.org
* shadow-cljs https://github.com/thheller/shadow-cljs

### Component definition

Components are defined with a macro called `defcomp`:

```clojure
(defcomp comp-space [w h]
  (div {:style {}}))
```

where `div` is a macro for creating virtual element for `<div>`.

The full code looks like:

```clojure
(ns respo.comp.space
  (:require [respo.core :refer [defcomp div]]))

(def style-space
  {:width "1px", :display "inline-block", :height "1px"})

(defn compute [w h] (if (some? w) (assoc style-space :width w) (assoc style-space :height h)))

(defcomp comp-space [w h]
  (div {:style (compute w h)}))
```

Internally, `defcomp` will expand the expression to:

```clojure
(def comp-space
  (create-comp :space
    (fn [w h]
      (fn [%cursor]
        (div {:style (compute w h)})))))
```

So `comp-space` is a function:

```clojure
(comp-space nil 16)
```

DOM properties are divided into `style` `event` and attributes. Specify them in HashMaps or nothing:

```clojure
(input
  {:style {:color "grey"},
   :on-input (on-text-state %cursor), ; a function for each event, will explain later
   ; attributes
   {:placeholder "A name"})
```

### Short hands

`<>` is a macro, like alias:

```clojure
(<> span text style)
```

expands to

```clojure
(span {:inner-text text, :style style})
```

Being a multiple arity macro, it also supports:

```bash
(<> span text)
(<> text)
```

`=<` is an alias for `comp-space`, just use it like that:

```clojure
(=< 8 nil) ; (comp-space 8 nil)
```

### States

A component can also be created with states.
`%cursor` is inserted with macro `defcomp` so no worries.

```clojure
(defn on-input [old-state %cursor]
  (fn [e dispatch! mutate!]
    (mutate! (:value e)))) ; will mutate component state(saved in global store)

(defcomp comp-demo [states]
  (let [state (or (:data states) "")] ; setting initial state with `(or nil "")`
    (input {:value state
            :on-input (on-input state %cursor)}))
```

`(mutate! s)` updates state of current component.
To update parents' states, use `(mutate! %cursor s)` with a right `%cursor`(advanced topic).

Component states are not saved locally with components, but as a tree inside the store. Suppose store is:

```clojure
{:states {}}
```

Use `respo.core/cursor->` to specify a new branch of the state tree:

```clojure
(cursor-> :demo comp-demo states)
```

Then the state of `comp-demo` would be in global store:

```clojure
{:states {:demo nil}}
```

Actually it's still `{:states {}}`, but it's like we got `nil` when you look into `(:demo state)`.

You also need `respo.cursor/mutate` to update state tree in the store:

```clojure
(defonce *store (atom {:states {}}))

(defn updater [store op op-data op-id]
  (case op
    :states (update store :states (mutate op-data))
    store))
```

The `op-data` in the example means "path" or "branch".

### Render to the DOM

In order to render, you need to define `store` and `states`.
Use Atoms here since they are the data sources that change over time:

```clojure
(defonce *store (atom {:states {}}))

(defn id! [] (.valueOf (js/Date.))

(defn dispatch! [op op-data]
  (let [op-id (id!))
        new-store (updater @*store op op-data op-id)]
    (reset! *store new-store)))

(def mount-target (.querySelector js/document "#app"))

(defn render-app! []
  (let [app (comp-container @*store)]
    (render! mount-target app dispatch!)))
```

Note that you need to define `dispatch!` function by yourself.

### Adding effects

To define effects, use `defeffect`:

```clojure
(defeffect effect-a [x y] [action el *local at-place?]
  (println "action" action el))
```

A vector is required to add effects into component:

```clojure
(defcomp comp-a [a b]
  [(effect-a a b)
   (div {})])
```

Effects will be called multiple during moumting, updating and unmounting with different `action` value.
Users need to detect and insert effects by need.

Effects can be shared across component, it's just a piece of data.
Dispatching actions is not allowed inside effects, which is unlike React.

### Rerender on updates

Better to render on page load and changes of data sources:

```clojure
(defn main! []
  (render-app!)
  (add-watch global-store :rerender render-app!))

(set! (.-onload js/window) main!)
```

To cooperate with hot swapping:

```clojure
(defn reload! []
  (clear-cache!)
  (render-app!))
```

Notice that `clear-cache!` is from `respo.core` and it clears component caches after code updated.
Caching is a mechanism to speed up virtual DOM rendering. It's invalidated after code changes.

### Handling events

To make state update, you need to pass a function to `:input` field in `:on`.
This function will be called with parameters of `event`(wrapped in `:original-event` of `e`), `dispatch!`(function we defined before), `mutate!`. `mutate!` changes a component state:

```clojure
(defn on-text-change [old-state]
  (fn [e dispatch! mutate!]
    (mutate! (:value e))))

(input
  {:value (:text task)
   :style style-input
   :on-input (on-text-change old-state)})
```

To handle a global action, call `dispatch!` with an action type and a parameter:

```clojure
(defn handle-remove [props]
  (fn [e dispatch! mutate!]
    (dispatch! :remove (:id (:task props)))))

(div
  {:style style-button,
   :on-click (handle-remove props)}
  (<> span "Remove" nil))
```

`dispatch!` will cause a change in `*store`. Also note previously `:on` was `:event`.

### Composing component

Reusing components is easy. They are wrapped functions that return components:

```clojure
(div
  {:style style-task}
  (comp-debug task {:left "160px"})
  (button {:style (style-done (:done task))})
  (comp-space 8 nil)
  (input
    {:value (:text task)
     :style style-input
     :on-input (on-text-change props state)})
  (comp-space 8 nil)
  (div
    {:style style-time}
    (span
      {:inner-text (:time state)
       :style style-time})))
```

### Compile and run

You may need a `shadow-cljs.edn` to configure the compiler:

```edn
{:source-paths ["src"]
 :dependencies [[mvc-works/hsl "0.1.2"]
                [respo/ui "0.1.9"]
                [respo "0.5.0"]]
 :builds {:app {:output-dir "target/"
                :asset-path "."
                :target :browser
                :modules {:main {:entries [app.main]}}
                :devtools {:after-load app.main/reload!}}}}
```

then you can compile it:

```bash
shadow-cljs watch app
```

Find the more in https://github.com/Respo/minimal-respo

Create an HTML with `<script src="main.js"></script>` in `target/` to run it.

```bash
http-server target/
```

I will be on [Twitter](https://twitter.com/jiyinyiyong) if you need help.
