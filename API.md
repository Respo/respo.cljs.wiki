
Respo API
----

### User APIs

Namespace | Function
---- | ----
`respo.macros` | [`defcomp`](defcomp) <br/> [`div`](div) <br/> [`<>`](expand-tag)
`respo.comp.space` | [`comp-space` or `=<`](comp-space)
`respo.comp.inspect` | [`comp-inspect`](comp-inspect)
`respo.core` | [`create-comp`](create-comp) <br/> [`create-element`](create-element) <br/> [`render!`](render_) <br/> [`clear-cache!`](clear-cache_) <br/> [`falsify-stage!`](falsify-stage_)
`respo.cursor` | [`with-cursor`](with-cursor) <br/> [`mutate`](mutate)
`respo.render.html` | [`make-html`](make-html) <br/> [`make-string`](make-string)

### Lower level APIs

Normally you don't need low level APIs, and the basic APIs are enough for building a apps.

I documented the APIs that can be useful.
It's possible to discover new features we have't noticed yet.

Namespace | Function
---- | ----
`respo.render.expand` | [`render-app`](render-app)
`respo.util.format` | [`purify-element`](purify-element) <br/> [`mute-element`](mute-element)
`respo.render.diff` | [`find-element-diffs`](find-element-diffs)
`respo.render.patch` | [`apply-dom-changes`](apply-dom-changes)
`respo.controller.client` | [`activate-instance!`](activate-instance_) <br/> [`patch-instance!`][patch-instance_]
