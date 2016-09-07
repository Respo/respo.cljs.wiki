For more details please read https://github.com/Respo/ssr-stages

### Rendering assumptions

Before talking about **S**erver **S**ide **R**endering(SSR), you should know about how Respo mounts and rerenders. There's a Atom called `global-element` which represents the virtual DOM of currently rendered HTML content on the page:

```clojure
(defonce global-element (atom nil))
```

And every time you call `render!`, it checks if old virtual DOM exists. If exists, it will do patching with `rerender-app` rather than mounting:

```clojure
(defn render! [markup target dispatch states-ref]
  (if (some? @global-element)
    (rerender-app markup target dispatch states-ref)
    (mount-app markup target dispatch states-ref)))
```

### What is SSR in Respo?

So SSR is there's already HTML in `<div id="app">{"some HTML existed"}</div>` and Respo need to patch the DOM in the first screen. And in order to generate the patches, we must prepare an old virtual DOM so that we can call diff function.

And note that the HTML transferred over the network does not bind events, and we need to bind them on client side. You will need `mute-element` function below for removing events from virtual DOM.

### `falsify-stage!` solution

How to prepare that virtual DOM? You have to render that by yourself. Since Respo components are like functions, it's not hard. Read code below:

```clojure
(defonce global-states (atom {}))

(defn -main []
  (if (not (empty? ssr-stages))
    (let [target (.querySelector js/document "#app")]
      (falsify-stage!
        target
        (mute-element
          (render-element
            (comp-container @store-ref ssr-stages)
            global-states))
        dispatch!)))
  (render-app!)
  (add-watch store-ref :changes render-app!)
  (add-watch states-ref :changes render-app!))
```

It can be divided into several steps:

* call `(comp-container store level-of-ssr)` to make component component
* call `(render-element component global-states)` to render component
* call `(mute-element element)` to remove events in the whole component tree
* call `(falsify-stage! target element dispatch!)` to reset `global-element` we talked above
* then call `render!` with `(render-app!)`

In `falsify-stage!` we also setup the event listener, and all listeners are finished registering after `render!` is called, i.e. DOM patching finished.

### Report bugs

This feature has not beed well tested in real world yet. Submit bugs at https://github.com/Respo/respo/issues