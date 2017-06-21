
## Server rendering

Virtual DOM can be rendered on a server.
Most of the Respo code is in `.cljc` files so it can be rendered with JVM.
But usually I use it with shadow-cljs in ClojureScript. Here's [a template to run ClojureScript in Node.js](https://github.com/minimal-xyz/minimal-shadow-cljs-nodejs).

Find out in the section: [SSR](SSR).

[`make-string`](make-string) is the function to render HTML. [`falsify-stage!`](falsify-stage_) is also useful to make first screen look smoother, make sure it's called before `render!`.

Notice that when rendering on server, events are not bound,
internally we use [`mute-element`](mute-element) to remove events before rendering.
Without [`falsify-stage!`](falsify-stage_), [`render!`](render_) function will remove existing DOM and mount the whole tree.
