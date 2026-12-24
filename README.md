# hx-vibe

Agent Skills for the htmx 4 projects on [vibehyper.media](https://vibehyper.media), as a Claude Code plugin marketplace. Each one teaches a coding agent a project: its markup, its server side, and the mistakes that are easy to make.

| Plugin | The project | Release |
|---|---|---|
| [hyperplot](plugins/hyperplot/) | Live charts your server draws as SVG. No client chart library. | [0.20.0](https://github.com/ironystock/hyperplot/releases/tag/v0.20.0), pre-release |
| [handrail](plugins/handrail/) | An agent-first extension for htmx 4: lets agents read and drive the same page a person uses. | [0.1.2](https://github.com/ironystock/handrail/releases/tag/v0.1.2), experimental |

## Claude Code

Add the marketplace once, then install the plugins you want:

```text
/plugin marketplace add ironystock/hx-vibe
/plugin install hyperplot@hx-vibe
/plugin install handrail@hx-vibe
```

The skill loads when a task calls for it. To update:

```sh
claude plugin marketplace update hx-vibe
claude plugin update hyperplot@hx-vibe
claude plugin update handrail@hx-vibe
```

## Codex, Cursor and others

```sh
npx skills add ironystock/hx-vibe
```

## Where it comes from

Every file is generated from the project's own docs at the release in the table, and each gotcha links to the lines it rests on. If something is wrong, open an issue here. Each plugin has its project's licence, in its folder.
