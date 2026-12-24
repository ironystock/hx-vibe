---
name: handrail
description: "Build and debug htmx 4 pages that agents can read and drive beside a person, with handrail (hx-handrail.js, htmx.handrail; npm htmx-ext-handrail, unpublished). Covers the attributes hx-handrail:confirm, hx-handrail:hidden, hx-handrail:secret, hx-handrail:tool and hx-handrail:description, the calls snapshot, query, act and publish (WebMCP), the page's allow, confirm and ruleApproval, the htmx:handrail:before:step, htmx:handrail:after:step, htmx:handrail:after:act and htmx:handrail:late events, results and error codes, the HX-Handrail and HX-Handrail-Result headers and the Go package hx. Use when the user mentions handrail, hx-handrail, htmx.handrail, HX-Handrail or WebMCP on an htmx page, or wants an agent to operate an htmx page, a person to approve what an agent does there, or a server to answer or refuse an agent (handrail needs htmx 4.0.2 or a later 4.x, not htmx 2). Not for htmx work that has no agents."
license: MIT
metadata:
  upstream: "github.com/ironystock/handrail v0.1.2 (43d36b4)"
  pin: "handrail @v0.1.2 (43d36b4) · spec 1 (working draft) · hx-handrail 0.1.2 · experimental"
  source: "https://handrail.vibehyper.media/skill/handrail/"
  generator: "vibehyper.media tools/tenant/gen.mjs; generated at the pin, not hand-edited"
---

# handrail

handrail is an extension for htmx 4, one script (`hx-handrail.js`, registered as `handrail`, with no `hx-ext`), that lets agents read and drive the same page a person uses. An agent calls `snapshot`, `query` and `act` on `htmx.handrail`. The markup says what a person must approve (`hx-handrail:confirm`), what agents can't see (`hx-handrail:hidden`) and which values they never get (`hx-handrail:secret`). `publish` registers the same tools, and named ones (`hx-handrail:tool`), with WebMCP, and every htmx request an agent causes carries `HX-Handrail: agent`. This skill is for writing those pages and the servers behind them.

Pin: handrail @v0.1.2 (43d36b4) · spec 1 (working draft) · hx-handrail 0.1.2 · experimental. Every name, attribute, header and code in this skill exists at that pin; if the project the user is in has another version, check upstream before relying on one.

Its state, from upstream: 0.1.2, experimental. The spec is a working draft, and `use` may still change. It isn't on npm. Publishing to WebMCP and named tools have run only against a stand-in, in browsers with a WebMCP flag switched on, and over the W3C WebMCP polyfill, which is not browser support. The client's browser tests have run in Microsoft Edge and Playwright's Chromium only. `HX-Handrail: agent` is a claim, never authentication: the server must authorize every request.

Check the project's htmx version before writing any markup: handrail needs htmx 4.0.2 or a later 4.x (its peer range is `>=4.0.2 <5`). If the project is on htmx 2.x, say that handrail needs htmx 4 first.

## Read next

One level deep, on demand:

- [references/gotchas.md](references/gotchas.md): Read an item in it before you write or debug the code that gotcha covers. Every gotcha in SKILL.md in full, under the same title, linked to the upstream lines it rests on.
- [references/page-guide.md](references/page-guide.md): Read this when you load handrail on a page, mark a control or write the confirm handler. Load order, marks, the confirm handler, `allow` and `ruleApproval`, and what approvals don't cover, from docs/htmx.md, upstream's guide for page authors.
- [references/client-api.md](references/client-api.md): Read this when you call `snapshot`, `query` or `act`, publish to WebMCP or write a named tool. The members of `htmx.handrail`, publishing to WebMCP, named tools and the limits to know, from client/README.md.
- [references/spec.md](references/spec.md): Read this when you need the exact rule behind a mark, a step, a result or an error code. The spec sections a page and its agents meet: attributes, configuration, the JavaScript API, events, labels, naming a control, `handrail_act` and its verbs, permission, results and error codes, publishing, named tools and security.
- [references/server.md](references/server.md): Read this when a server reads `HX-Handrail`, in any language. The Go helpers in short, the agent request header and the server contract: reading `HX-Handrail`, answering an agent, refusing one and rendering marks.
- [references/go-api.md](references/go-api.md): Read this when the server is Go. The Go package `hx`: every exported declaration, its doc comment's first paragraph and one example where upstream has one.

## Gotchas

Condensed from upstream's client/README.md, spec/spec.md, docs/htmx.md, README.md and hx/hx.go. [references/gotchas.md](references/gotchas.md) has each one in full under the same title, linked to the lines it rests on at the pin: read the item there before you write or debug the code it covers. [htmx 4.0.2] marks what depends on the htmx version.

- **Set a confirm handler, or marked actions fail**. Call `htmx.handrail.use({ confirm })`. Without it no person is asked, and an agent's step on `hx-handrail:confirm` or `hx-confirm` fails unless your rule approves it.
- **`HX-Handrail: agent` is a claim, never authentication**. Authorize every request the same way first, then only be stricter with one that has the header. A request without it may still come from an agent.
- **Marks restrict agents only, and `hx-handrail:hidden` isn't access control**. To ask people too, use `hx-confirm`. A hidden element is still in the page, and another control may trigger its request: enforce every rule on the server.
- **A mark is not a wall around an action**. A page script's own `fetch()`, a timer over a second late and some `form.submit()` calls go ahead unasked. The server must authorize every request.
- **Put the mark on the control that acts**. A form's mark covers submitting it and its buttons, not requests its fields make or a plain link. If a field's script submits the form, mark that field.
- **The confirm handler shows everything, with `textContent`**. Never `innerHTML`: values can come from an agent or another user. Show the sentence, control, submitter, foreign origin and every entry, marking the agent's.
- **Show `ask.value` whenever it isn't `undefined`**. `false`, `""` and an empty list are values: test for `undefined`, not for truthiness, or the person approves a value they never saw.
- **Approve only on a trusted `click`, after 500 ms**. Check `event.isTrusted`. Don't use `submit`, which is trusted even when a script caused it. An earlier click can be the end of a double-click.
- **Make the confirm dialog modal and `hx-handrail:hidden`**. Close it when `signal` aborts. If you reuse one `<dialog>`, ignore a `close` event that arrives while it is open, or it can decline the next question.
- **The question can't show headers, unticked checkboxes or secrets**. Say what a header changes in the mark's sentence, and mark a checkbox itself if unticking it matters. A withheld value arrives as `"[secret]"`.
- **`allow` is asked about steps as well as requests**. `request` can be absent: write `!request || …` or `request?.method`. An exception, or anything but `true` or `'approve'`, refuses the step.
- **Return `'approve'` for named paths only**. `true` never answers a confirm. `'approve'` does, with `ruleApproval: true`, but never for WebMCP. An injected agent gets whatever the rule approves.
- **`publish` needs an `allow` of its own**. Without one it rejects. Publish the least that does the job: by default a browser's agent can read every control that isn't hidden, and ask to operate it.
- **`hx-csp` and `hx-preload="click"` get round the marks**. With `hx-csp`, give every marked element its nonce, or its marks are removed. Keep `hx-preload="click"` off anything that needs a confirm: it fetches first.
- **Load htmx, then handrail, before any other extension** [htmx 4.0.2]. Your own script comes after both. Don't `defer` htmx or handrail. An extension that cancels an event hides it from the ones after it. There is no `hx-ext`.
- **A page that sets `extensions` in `htmx-config` must list `handrail`** [htmx 4.0.2]. Left out, htmx refuses the registration and handrail does nothing at all.
- **handrail isn't on npm: copy the script**. Take `client/hx-handrail.js`, or its `.min.js`, from the repo at the release tag, and serve it from your own origin.
- **Give every row that has buttons a stable `id`** [htmx 4.0.2]. Without one, a morph can hand one row's button to another row, and the answer to an approved request can replace the wrong row.
- **A request waiting for approval holds its `hx-sync` queue**. Elements that share the queue wait too, even when a person uses them. A newer request with the `replace` strategy aborts the one that is waiting.
- **Poll in whole seconds** [htmx 4.0.2]. `every 2s`, never `every 1.5s`: htmx 4.0.2 then polls every millisecond.
- **Leave `changed` off a `change` trigger**. With `hx-trigger="change changed"`, a person who declines an agent's value and later picks it themselves sends nothing.
- **What keeps a named tool from being published**. No `hx-handrail:description` or `aria-description`, or a required field that is hidden, secret or a file input. For a hidden or secret one, nothing says why.
- **A named tool is published only while a person could see it**. handrail looks again only when htmx processes or swaps. If your script opens a `<dialog>` that holds one, call `htmx.process` on it as it opens and closes.
- **In rows, repeat one tool name and one description**. The rows then share one tool with a required `row`. With different descriptions or schemas, or the same name twice outside rows, none is published.
- **Refuse an agent with 403, `HX-Reswap: none` and no body** [htmx 4.0.2]. `hx.Refuse` does this. Keep `hx-status` for `403`, `40x` or `4xx` off a control the server may refuse, inherited too: it overrides `HX-Reswap: none`.
- **If an answer differs by the header, send `Vary: HX-Handrail`**. On every version, the person's included, or a cache could serve one to the other. `hx.RefuseAgent` adds it; otherwise call `hx.AddVary`.
- **Answer a failed form with 422 and the form itself** [htmx 4.0.2]. Never a 200 that contains an error: a 4xx or 5xx fails the agent's step. Tie each field error to its field with `aria-describedby`.

## Load order

htmx, then handrail, then the page's own script. Don't `defer` htmx or handrail, and load handrail before any other htmx extension. Copy `client/hx-handrail.js`, or `client/hx-handrail.min.js`, the same script minified, from [client/ at v0.1.2 (43d36b4)](https://github.com/ironystock/handrail/tree/43d36b41a8b2/client) and serve it from the project's own origin. A page that sets `extensions` in `htmx-config` must list `handrail`. Upstream's tags, verbatim:

*From [docs/htmx.md, lines 14–18](https://github.com/ironystock/handrail/blob/43d36b41a8b2/docs/htmx.md#L14-L18) at v0.1.2 (43d36b4):*

```html
<script src="/js/htmx.min.js"></script>
<script src="/js/hx-handrail.js"></script>
<script src="/js/app.js"></script>
```

## Marks

Marks restrict agents only: to ask people as well, use `hx-confirm`. [page-guide.md](references/page-guide.md) says what a mark covers, on a control and on a form.

*From [docs/htmx.md, lines 39–42](https://github.com/ironystock/handrail/blob/43d36b41a8b2/docs/htmx.md#L39-L42) at v0.1.2 (43d36b4):*

```html
<button hx-delete="/issues/4" hx-target="closest tr" hx-swap="delete"
        hx-handrail:confirm="Deletes #4. This can't be undone.">Delete</button>
```

## The confirm handler

Without one, an action that needs a person fails as `needs-person`. `showConfirm(ask, { signal })` is the page's own function: it returns a promise, and only `true` approves. [page-guide.md](references/page-guide.md) lists what its dialog has to show and ignore, and upstream's example has a full one, [examples/issues/static/app.js](https://github.com/ironystock/handrail/blob/43d36b41a8b2/examples/issues/static/app.js).

*From [docs/htmx.md, lines 63–65](https://github.com/ironystock/handrail/blob/43d36b41a8b2/docs/htmx.md#L63-L65) at v0.1.2 (43d36b4):*

```js
htmx.handrail?.use({ confirm: showConfirm });
```

## Acting on the page

`act` runs its steps in order, waits for htmx after each and stops at the first failure. It never throws: read `error.code` and `error.outcome` in what it resolves with ([spec.md](references/spec.md) lists the codes). To press, follow or submit, the label must be exact; add `row` or `section` when several controls share it.

*From [client/README.md, lines 36–45](https://github.com/ironystock/handrail/blob/43d36b41a8b2/client/README.md#L36-L45) at v0.1.2 (43d36b4):*

```js
htmx.handrail.use({
  allow: ({ request }) => request?.method !== 'DELETE',
  confirm: (about, { signal }) => showMyDialog(about, signal) // a promise of true, or anything else for no
});
const result = await htmx.handrail.act({ steps: [
  { do: 'set', label: 'Project name', value: 'Atlas' },
  { do: 'press', label: 'Save settings' }
] });
```

## Where this comes from

Generated by vibehyper.media from upstream github.com/ironystock/handrail at v0.1.2 (43d36b4): https://handrail.vibehyper.media/skill/handrail/ (install notes there). Upstream's example, running in the page: https://handrail.vibehyper.media/cookbook/issues/. The Go API: https://handrail.vibehyper.media/reference/go/. The reference pages as one file: https://handrail.vibehyper.media/llms-full.txt. Licence: MIT, upstream's text in [LICENSE](LICENSE).
