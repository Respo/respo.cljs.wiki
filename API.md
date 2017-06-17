
Respo API
----

### User APIs

##### `respo.alias`

* [div](div)
* [create-comp](create-comp)
* [create-element](create-element)

##### `respo.comp.text`

* [comp-code](comp-code)
* [comp-text](comp-text)

##### `respo.comp.space`

* [comp-space](comp-space)

##### `respo.comp.debug`

* [comp-debug](comp-debug)

##### `respo.core`

* [render!](render_)
* [clear-cache!](clear-cache_)
* [falsify-stage!](falsify-stage_)

##### `respo.cursor`

* [with-cursor](with-cursor)
* [mutate](mutate)

##### `respo.render.html`

* [make-html](make-html)
* [make-string](make-string)

### Lower level APIs

Normally you don't need low level APIs, and the basic APIs are enough for building a apps.

I documented the APIs that can be useful.
It's possible to discover new features we have't noticed yet.

##### `respo.render.expander`

* [render-app](render-app)

##### `respo.util.format`

* [purify-element](purify-element)
* [mute-element](mute-element)

##### `respo.render.differ`

* [find-element-diffs](find-element-diffs)

##### `respo.render.patcher`

* [apply-dom-changes](apply-dom-changes)

##### `respo.controller.client`

* [activate-instance](activate-instance)
* [mutate-factory](mutate-factory)
* [release-instance](release-instance)

##### `respo.controller.deliver`

* [build-deliver-event](build-deliver-event)
* [patch-instance](patch-instance)
