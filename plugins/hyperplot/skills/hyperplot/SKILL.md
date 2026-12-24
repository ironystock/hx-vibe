---
name: hyperplot
description: "Build and debug live charts that a server renders as SVG, with hyperplot and its htmx 4 extension hx-plot (hx-plot.js, registered as plot; npm htmx-ext-plot, unpublished). Covers the page markup (hx-plot:autosize, hx-plot:brush, innerMorph swaps, hx-ptag polling, hx-sse streams), the hp-* request parameters (hp-w, hp-h, hp-chart, hp-x, hp-series, hp-key, hp-x0, hp-x1), the htmx:plot:resize, htmx:plot:select, htmx:plot:brush events, the wire spec a server in Go, Python, Node or any language must follow, the Go reference packages (client, hx, plot, scale) and the htmx 4.0.2 gotchas. Use when the user mentions hyperplot, hx-plot, htmx-ext-plot, htmx 4 charts or hp-* parameters, or wants server-rendered SVG charts that update live with htmx 4, in Go, Python or Node (hx-plot needs htmx 4.0.2 or later, not htmx 2). Not for htmx work that has no charts."
license: MIT
metadata:
  upstream: "github.com/ironystock/hyperplot v0.20.0 (0592e98)"
  pin: "hyperplot @v0.20.0 (0592e98) · spec 1 (draft) · hx-plot 0.20.0 · pre-release"
  source: "https://hyperplot.vibehyper.media/skill/hyperplot/"
  generator: "vibehyper.media tools/tenant/gen.mjs; generated at the pin, not hand-edited"
---

# hyperplot

hyperplot draws charts on the server as SVG, and its htmx 4 extension `hx-plot.js` (registered as `plot`, with no `hx-ext`) keeps them live: htmx swaps each new frame in with `innerMorph`, and the extension carries tooltips, the keyboard position and open data tables across each swap and slides a time window that moved. A language-neutral wire spec fixes what a server writes and reads, so the server can be Go (the reference packages in `github.com/ironystock/hyperplot`), Python, Node or anything else. There is no client chart library. Optional companions: `hx-plot-brush.js`, `hx-plot-tween.js` and `hx-plot-marks.js`; stylesheet `hx-plot.css`.

Pin: hyperplot @v0.20.0 (0592e98) · spec 1 (draft) · hx-plot 0.20.0 · pre-release. Every name, attribute, parameter, header and value form in this skill exists at that pin; if the project the user is in pins another version, check upstream before relying on one. Pre-release: the npm package `htmx-ext-plot` is unpublished, and the Go module is tagged v0.20.0.

Check the project's htmx version before writing any markup: hx-plot needs htmx 4.0.2 or a later 4.x (the package's peer range is `>=4.0.2 <5`). If the project is on htmx 2.x, say that hx-plot needs htmx 4 first: its attributes, events and swaps don't exist in htmx 2 (see "htmx 2 habits" under Gotchas).

## Read next

One level deep, on demand:

- [references/gotchas.md](references/gotchas.md): Read an item in it before you write or debug the code that gotcha covers. Every gotcha in SKILL.md in full, under the same title, linked to the upstream lines it rests on.
- [references/extension.md](references/extension.md): Read this when you write page markup, or a handler that reads the extension's requests. The extension surface: loading, attributes, `hp-*` request parameters, headers, events, configuration, keyboard, names, migrating from 0.1.
- [references/wire-spec.md](references/wire-spec.md): Read this when you write a server that renders charts, in any language. The spec sections a server writes to: value forms, the chart document, ids, hover metadata (tips JSON), escaping, geometry, row keys, sizes, gesture parameters.
- [references/go-api.md](references/go-api.md): Read this when the server is Go. The Go reference packages: every exported declaration, its doc comment's first paragraph and one example where upstream has one.
- [references/patterns.md](references/patterns.md): Read this when you build a live chart. The live-update patterns of docs/htmx.md (polling, SSE, filters, multi-target, drill-down, brush to zoom, sliding windows) and autosize, each with the upstream example it runs in.
- [references/server-checklist.md](references/server-checklist.md): Read this before you call a server done. The conformance checklist by level, the mistakes that are easy to make, checking output with hpcheck, the production checklist and errors.

## Gotchas

Condensed from upstream's docs/htmx.md (its htmx 4 gotchas and production checklist), the pitfalls in docs/DESIGN.md, the server guide, the spec and the Go API docs. [references/gotchas.md](references/gotchas.md) has each one in full under the same title, linked to the lines it rests on at the pin: read the item there before you write or debug the code it covers. [htmx 4.0.2] marks what depends on the htmx version.

- **Write polling intervals in whole units** [htmx 4.0.2]. `every 2s` or `every 1500ms`, never `every 1.5s`: htmx 4.0.x then polls about as fast as its requests return.
- **Load htmx and its own extensions without `defer`; there is no `hx-ext`** [htmx 4.0.2]. Load htmx, then its extensions. `hx-plot.js` and its companions may defer, all of them or none, after htmx.
- **A page that restricts `htmx.config.extensions` must list `plot`** [htmx 4.0.2]. Left out, the extension does nothing at all. A page that doesn't set the list needs nothing.
- **Every response swaps except `204` and `304`: set `noSwap`, answer failures with `204`** [htmx 4.0.2]. Set `noSwap` to `[204,304,"4xx","5xx"]` before htmx loads. Answer a failure, or a gesture that doesn't parse, with `204`, never a `500` with a body.
- **Swap with `innerMorph` into a wrapper**. The `hx-*` attributes go on the wrapper, not on the `<svg>`. Use `outerMorph` only when the answer must change the wrapper itself, as a zoom does.
- **Set a stable `Chart.ID` and pin each series' `Slot`**. The default ID changes when a filter adds or removes a series, so the chart is replaced instead of animated. Without a pinned `Slot`, colours shift.
- **Never morph a new `hx-sse:connect` URL into a live element** [htmx 4.0.2]. The old stream keeps reconnecting, and a morph that inserts a new one opens two. Replace the element from its parent with `innerHTML` or `outerHTML` instead.
- **A stream that can't start answers `503` with `HX-Reswap: none`** [htmx 4.0.2]. Never `204`: any 2xx makes every open tab reconnect about twice a second. Inside a stream, skip a frame that fails to render.
- **`htmx:plot:resize` doesn't bubble**. Its `hx-trigger` goes on the `hx-plot:autosize` element itself, with a `load` trigger too, because it doesn't fire for the first size.
- **`load` doesn't send a seeded `hx-ptag`: use `load delay:1ms`** [htmx 4.0.2]. `load` fires before hx-ptag reads the attribute. The polling handler calls `hx.CheckPTag` before it writes the body.
- **Render at the reported width only; `hx-plot:autosize="both"` only when CSS fixes the height**. Otherwise the chart grows on every poll and no poll is ever a `304`. Clamp `hp-w` and `hp-h` to 50–4096.
- **The brush, the zoom form, "Back to live" and the poller share one `hx-sync` queue**. Under one `.zoom`: brush `replace`, poller `closest .zoom:drop`, form and link `closest .zoom:replace`. Without it a late poll swaps the unzoomed chart back.
- **A brush, "Back to live" and a zoomed poll each get their own answer**. A brush and "Back to live" are answered with the whole polling element, never a bare chart. A zoomed poll draws its `from` and `to` exactly as they are, or answers `204`.
- **Treat every `hp-*` value as input: parse, order, bound, escape**. `hp-x` must match a key your server wrote, `hp-x0` can be greater than `hp-x1`, and a range is bounded by your data before it drives a query.
- **`hp-key` is optional even on a keyed chart; `hp-x` always comes**. Find the selection by `hp-x` (and `hp-series` when it comes), and use `hp-key` only to pick one point among several at that x.
- **Keyed dots beside a line: load `hx-plot-marks.js`**. Load it after `hx-plot.js`. Without it, a click meant for a small dot can take another point's row.
- **Select dots as `.hp-dot`, not `circle.hp-dot`**. With `Dot.Symbol` or `Dot.Symbols` a dot is a `path.hp-dot`, not a circle. CSS or a script that names `circle.hp-dot` misses it.
- **Take `hx-plot.js` and its companions from one release**. Update them together. An older `hx-plot-marks.js` ignores dots drawn as symbols, and an older `hx-plot-tween.js` loses track of them in Safari.
- **Write the value forms exactly**. Numbers as JavaScript prints them (`2.5`, never `2.0`), times as RFC 3339 in UTC with `Z` and no trailing fraction zeros, text escaped by the XML rules.
- **Under `script-src 'self'`: no `hx-on`, no trigger filters, no `js:` values, no inline `Chart.Standalone`** [htmx 4.0.2]. htmx compiles the first three, which `script-src` blocks; `style-src` blocks the last one's inline `<style>`. Use `hx-trigger` or a listener in a script file.
- **A modified click still selects: filter it in the page, not the server** [htmx 4.0.2]. The held keys are only in the event's detail, never in the request. Filter the trigger on them; under `script-src 'self'`, stop the event in a capture listener.
- **Morphs remove attributes the server didn't send** [htmx 4.0.2]. The extension keeps `open` on a `<details>` that holds a chart's table. For anything else, list the attribute in `morphIgnore`, keeping the default `data-htmx-powered`.
- **`data-hp-active` is the client's: never render it**. `hx-plot-marks.js` sets it on the active keyed mark: ring it with `.hp [data-hp-active] { … }`. Upstream's checks reject a chart that carries it.
- **htmx 2 habits that don't carry over** [htmx 4.0.2]. Inheritance is explicit (`hx-target:inherited`), events are `htmx:after:swap`, a stream is `hx-sse:connect`, and morphing is the core `innerMorph`, with no idiomorph.
- **One URL, page or fragment: send `Vary: HX-Request, HX-Request-Type`**. Otherwise a cache can serve the fragment to a direct visit.
- **Sliding windows: fix the domain and keep one point before it**. Set `X.TimeDomain` to the window, not to the data's extent, and write it exactly in `data-hp-x`: a rounded one makes a slide look like a zoom, and it snaps.
- **`X.CategoryFormat`, `X.KeepTick`, `Dot.LabelFormat` and `Dot.ValueFormat` must be pure**. Renders may run concurrently: give the same answer for the same input, and keep no state between calls.
- **With `Dot.OmitMissing`, identify a tooltip entry by its slot and name, never its position**. The series is left out of a row where it has no point, so a row's entries need not line up with the series or the table's columns.
- **`Line.PointRadius` is validated even without `Points`**. 0 means the default 4 px; any other value must be in [0.5, 100], or the render returns an error.
- **`X.WrapLabels` reserves the second row even when nothing wraps**. The plot is that much shorter on every render, and in exchange it doesn't move as the data changes. X band axes only.
- **`Dot.LabelsAvoidLines` moves labels, but never drops or adds one**. A label with no position clear of the lines stays where it was, and a moved one may sit farther from its dot.
- **`X.KeepTick` labels that collide: the later wins**. The last kept label always shows; one just before it may not. `KeepTick` is passed the category, not the label `CategoryFormat` returns.
- **Say it is pre-release; the npm package is unpublished**. Don't install it from npm or load it from a CDN: copy the scripts and the stylesheet from upstream `client/`, or serve them from Go. Names may still change.

## Load order

The stylesheet, htmx, the htmx extensions you use, then `hx-plot.js` and its companions, with the `htmx-config` meta tag in the `<head>` before htmx. Upstream's setup, verbatim:

*From [docs/htmx.md, lines 72–84](https://github.com/ironystock/hyperplot/blob/0592e9879bb6/docs/htmx.md#L72-L84) at v0.20.0 (0592e98):*

```html
<link rel="stylesheet" href="/static/hx-plot.css">

<script src="https://cdn.jsdelivr.net/npm/htmx.org@4.0.2/dist/htmx.min.js"></script>
<!-- Only the htmx extensions you use: -->
<script src="https://cdn.jsdelivr.net/npm/htmx.org@4.0.2/dist/ext/hx-ptag.js"></script>
<script src="https://cdn.jsdelivr.net/npm/htmx.org@4.0.2/dist/ext/hx-sse.min.js"></script>
<!-- The chart extension, and its optional companions: -->
<script src="/static/hx-plot.js"></script>
<script src="/static/hx-plot-brush.js"></script>  <!-- brushing (pattern 6) -->
<script src="/static/hx-plot-tween.js"></script>  <!-- animates value changes in Safari -->
<script src="/static/hx-plot-marks.js"></script>  <!-- keyed dots in line charts (pattern 5) -->
```

*From [docs/htmx.md, lines 112–114](https://github.com/ironystock/hyperplot/blob/0592e9879bb6/docs/htmx.md#L112-L114) at v0.20.0 (0592e98):*

```html
<meta name="htmx-config" content='{"noSwap":[204,304,"4xx","5xx"]}'>
```

## Strict CSP

Upstream's policy for self-hosted assets:

*From [docs/htmx.md, lines 1246–1249](https://github.com/ironystock/hyperplot/blob/0592e9879bb6/docs/htmx.md#L1246-L1249) at v0.20.0 (0592e98):*

```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self';
  img-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'self'
```

Under it, `script-src 'self'` blocks the CDN tags in the load order above, so htmx never loads. Either self-host htmx and its extensions as well, or add the pinned release's directory, `https://cdn.jsdelivr.net/npm/htmx.org@4.0.2/dist/`, to `script-src`: never the bare origin `https://cdn.jsdelivr.net`, which serves any package anyone publishes. Add Subresource Integrity (`integrity` and `crossorigin`) to those tags too. Upstream: [docs/htmx.md, lines 1251–1257](https://github.com/ironystock/hyperplot/blob/0592e9879bb6/docs/htmx.md#L1251-L1257) at v0.20.0 (0592e98).

## Serving the files from Go

The page's `/static/` files come from upstream `client/` or from Go: the `client` package serves the scripts (it has no CSS handler), and the stylesheet is `plot.Stylesheet()`, the same bytes as `hx-plot.css`. Upstream's routes, verbatim:

*From [docs/htmx.md, lines 129–149](https://github.com/ironystock/hyperplot/blob/0592e9879bb6/docs/htmx.md#L129-L149) at v0.20.0 (0592e98):*

```go
import (
	"net/http"

	"github.com/ironystock/hyperplot/plot"
	"github.com/ironystock/hyperplot/client"
)

func routes(mux *http.ServeMux) {
	css := []byte(plot.Stylesheet())
	mux.HandleFunc("GET /static/hx-plot.css", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "text/css; charset=utf-8")
		w.Write(css)
	})
	// The embedded scripts, with Content-Type, ETag and Cache-Control.
	mux.Handle("GET /static/hx-plot.js", client.Handler())
	mux.Handle("GET /static/hx-plot-brush.js", client.BrushHandler())
	mux.Handle("GET /static/hx-plot-tween.js", client.TweenHandler())
	mux.Handle("GET /static/hx-plot-marks.js", client.MarksHandler())
}
```

## The minimal page

The README's quick start: the tags, then a server-rendered chart in an element that refreshes it. The handler behind `hx-get` answers with the chart's SVG (patterns.md has full handlers).

*From [README.md, lines 192–198](https://github.com/ironystock/hyperplot/blob/0592e9879bb6/README.md#L192-L198) at v0.20.0 (0592e98):*

```html
<!-- Don't swap error pages from proxies or middleware over the charts. -->
<meta name="htmx-config" content='{"noSwap":[204,304,"4xx","5xx"]}'>
<link rel="stylesheet" href="/static/hx-plot.css">
<script src="https://cdn.jsdelivr.net/npm/htmx.org@4.0.2/dist/htmx.min.js"></script>
<script src="/static/hx-plot.js"></script>
```

*From [README.md, lines 209–214](https://github.com/ironystock/hyperplot/blob/0592e9879bb6/README.md#L209-L214) at v0.20.0 (0592e98):*

```html
<div hx-get="/charts/latency" hx-trigger="every 2s, htmx:plot:resize"
     hx-swap="innerMorph" hx-plot:autosize>
  <svg xmlns="http://www.w3.org/2000/svg" id="latency" class="hp hp-anim" data-hp="1" …>…</svg>
</div>
```

## Where this comes from

Generated by vibehyper.media from upstream github.com/ironystock/hyperplot at v0.20.0 (0592e98): https://hyperplot.vibehyper.media/skill/hyperplot/ (install notes there). The docs: https://hyperplot.vibehyper.media/docs/ and https://hyperplot.vibehyper.media/reference/; every page as one file (fixture SVGs and duplicated example code given as links): https://hyperplot.vibehyper.media/llms-full.txt. Licence: MIT, upstream's text in [LICENSE](LICENSE).
