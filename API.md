
Respo API
----

### User APIs

* `respo.alias`
* * [div](docs/div.md)
* * [create-comp](docs/create-comp.md)
* * [create-element](docs/create-element.md)
* `respo.comp.text`
* * [comp-code](docs/comp-code.md)
* * [comp-text](docs/comp-text.md)
* `respo.comp.space`
* * [comp-space](docs/comp-space.md)
* `respo.comp.debug`
* * [comp-debug](docs/comp-debug.md)
* `respo.core`
* * [render!](docs/render_.md)
* * [clear-cache!](docs/clear-cache_.md)
* * [falsify-stage!](docs/falsify-stage_.md)
* `respo.cursor`
* * [with-cursor](docs/with-cursor.md)
* * [mutate](docs/mutate.md)
* `respo.render.html`
* * [make-html](docs/make-html.md)
* * [make-string](docs/make-string.md)

### Lower level APIs

Normally you don't need low level APIs, and the basic APIs are enough for building a apps.

I documented the APIs that can be useful.
It's possible to discover new features we have't noticed yet.

* `respo.render.expander`
* * [render-app](docs/render-app.md)
* `respo.util.format`
* * [purify-element](docs/purify-element.md)
* * [mute-element](docs/mute-element.md)
* `respo.render.differ`
* * [find-element-diffs](docs/find-element-diffs.md)
* `respo.render.patcher`
* * [apply-dom-changes](docs/apply-dom-changes.md)
* `respo.controller.client`
* * [activate-instance](docs/activate-instance.md)
* * [mutate-factory](docs/mutate-factory.md)
* * [release-instance](docs/release-instance.md)
* `respo.controller.deliver`
* * [build-deliver-event](docs/build-deliver-event.md)
* * [patch-instance](docs/patch-instance.md)
