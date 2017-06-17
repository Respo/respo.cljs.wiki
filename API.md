
Respo API
----

### User APIs

Namespace | Function
---- | ----
respo.macros | [defcomp](defcomp)
respo.alias | [div](div) <br/> [create-comp](create-comp) <br/> [create-element](create-element)
respo.comp.text | [comp-code](comp-code) <br/> [comp-text](comp-text)
respo.comp.space | [comp-space](comp-space)
respo.comp.debug | [comp-debug](comp-debug)
respo.core | [render!](render_) <br/> [clear-cache!](clear-cache_) <br/> [falsify-stage!](falsify-stage_)
respo.cursor | [with-cursor](with-cursor) <br/> [mutate](mutate)
respo.render.html | [make-html](make-html) <br/> [make-string](make-string)

### Lower level APIs

Normally you don't need low level APIs, and the basic APIs are enough for building a apps.

I documented the APIs that can be useful.
It's possible to discover new features we have't noticed yet.

Namespace | Function
---- | ----
respo.render.expander | [render-app](render-app)
respo.util.format | [purify-element](purify-element) <br/> [mute-element](mute-element)
respo.render.differ | [find-element-diffs](find-element-diffs)
respo.render.patcher | [apply-dom-changes](apply-dom-changes)
respo.controller.client | [activate-instance](activate-instance) <br/> [mutate-factory](mutate-factory) <br/> [release-instance](release-instance)
respo.controller.deliver | [build-deliver-event](build-deliver-event) <br/> [patch-instance](patch-instance)
