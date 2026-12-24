# handrail

Teaches Claude to build htmx 4 pages that an AI agent and a person can use together, where the person approves the actions you mark.

```text
/plugin marketplace add ironystock/hx-vibe
/plugin install handrail@hx-vibe
```

## Try it

- "Let an AI agent work on this htmx page, but ask the person before it deletes anything."
- "Let my assistant fill in this settings form while the user watches."
- "Have my Go server refuse my assistant's requests to the billing endpoint, but let people use it."

Claude loads the skill when a request like these comes up, reads the reference files it needs, and writes the code in your project. To load it yourself, type `/handrail:handrail`.

## What it runs and fetches

Nothing. The plugin is Markdown and an icon: no hooks, scripts or servers, and it collects no data. The code Claude writes with it uses a copy of handrail's script, which you or Claude take from its GitHub repository, and may add the handrail module to a Go project.

## If something goes wrong

- **The skill doesn't load:** name handrail in your request, or type `/handrail:handrail`.
- **The page does nothing:** check the page's htmx version. handrail needs htmx 4.0.2 or a later 4.x, and doesn't work with htmx 2.
- **A name doesn't exist:** this plugin is for handrail 0.1.2. Check which release your project has.
- **Anything else:** [open an issue](https://github.com/ironystock/hx-vibe/issues).

[handrail](https://github.com/ironystock/handrail) is experimental. Docs: <https://handrail.vibehyper.media>
