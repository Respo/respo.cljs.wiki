
Respo API
----

### User APIs

Namespace | Function
---- | ----
`respo.macros` | [`defcomp`](defcomp) <br/> [`div`](div) <br/> [`<>`](expand-tag) <br/> [`cursor->`](cursor-_) <br/> [`list->`](list-_) <br/> [`action->`](action-_) <br/> [`mutation->`](mutation-_)
`respo.comp.space` | [`comp-space` or `=<`](comp-space)
`respo.comp.inspect` | [`comp-inspect`](comp-inspect)
`respo.core` | [`create-comp`](create-comp) <br/> [`create-element`](create-element) <br/> [`render!`](render_) <br/> [`clear-cache!`](clear-cache_) <br/> [`realize-ssr!`](realize-ssr_)
`respo.cursor` | [`mutate`](mutate)
`respo.render.html` | [`make-string`](make-string)

### Lower level APIs

Normally you don't need low level APIs, and the basic APIs are enough for building a apps.

I documented the APIs that can be useful.
It's possible to discover new features we have't noticed yet.

Namespace | Function
---- | ----
`respo.render.expand` | [`render-app`](render-app)
`respo.util.format` | [`purify-element`](purify-element) <br/> [`mute-element`](mute-element) <br/> [`path-data`](path-data)
`respo.render.diff` | [`find-element-diffs`](find-element-diffs)
`respo.render.patch` | [`apply-dom-changes`](apply-dom-changes)
`respo.controller.client` | [`activate-instance!`](activate-instance_) <br/> [`patch-instance!`](patch-instance_)
