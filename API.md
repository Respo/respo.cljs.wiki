
Respo API
----

### User APIs

* `respo.alias`
* * [div](docs/div)
* * [create-comp](docs/create-comp)
* * [create-element](docs/create-element)
* `respo.comp.text`
* * [comp-code](docs/comp-code)
* * [comp-text](docs/comp-text)
* `respo.comp.space`
* * [comp-space](docs/comp-space)
* `respo.comp.debug`
* * [comp-debug](docs/comp-debug)
* `respo.core`
* * [render!](docs/render_)
* * [clear-cache!](docs/clear-cache_)
* * [falsify-stage!](docs/falsify-stage_)
* `respo.cursor`
* * [with-cursor](docs/with-cursor)
* * [mutate](docs/mutate)
* `respo.render.html`
* * [make-html](docs/make-html)
* * [make-string](docs/make-string)

### Lower level APIs

Normally you don't need low level APIs, and the basic APIs are enough for building a apps.

I documented the APIs that can be useful.
It's possible to discover new features we have't noticed yet.

* `respo.render.expander`
* * [render-app](docs/render-app)
* `respo.util.format`
* * [purify-element](docs/purify-element)
* * [mute-element](docs/mute-element)
* `respo.render.differ`
* * [find-element-diffs](docs/find-element-diffs)
* `respo.render.patcher`
* * [apply-dom-changes](docs/apply-dom-changes)
* `respo.controller.client`
* * [activate-instance](docs/activate-instance)
* * [mutate-factory](docs/mutate-factory)
* * [release-instance](docs/release-instance)
* `respo.controller.deliver`
* * [build-deliver-event](docs/build-deliver-event)
* * [patch-instance](docs/patch-instance)
