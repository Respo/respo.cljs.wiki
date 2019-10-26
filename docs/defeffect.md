
## `defeffect`

Add effects:

```clojure
(defefect effect-a [a b] [a' b'] [action el]
  (case action
    :mount (println "mounted")
    :unmount (println "will unmount")
    :update (println "updated")
    (do)))

(defcomp comp-a [x y z]
  [(effect-a a b)
    (div {}
      (<> "DEMO"))])
```

* `[a b]` are arguments, `[a' b']` are old arguments,
* `action` can be `:mount` `:update` or `:unmount`,
* `el` refers to root element of component.

Notice that to add effects into component, we need to use a vector.
So it's also possible to add multiple effects here:

```clojure
[(defeffect-a a b)
 (defeffect-b c d)
 (div {})]
```

Respo is different from React. You can not dispatch action during rendering, or inside effects.
So there will be no access to `mutate!` or `dispatch!`, and should not have actions.

