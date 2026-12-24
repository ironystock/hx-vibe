# hyperplot

Teaches Claude to add live charts to htmx 4 pages. Your server draws them as SVG, in Go, Python, Node or any other language, with no chart library in the browser.

## Try it

- "Add a latency chart to my htmx page that refreshes every few seconds. The server is Go."
- "Stream sensor readings from FastAPI into a chart that moves as they arrive."
- "When I filter out a series, my chart jumps and the colours change. Why?"

Claude loads the skill when a request like these comes up, reads the reference files it needs, and writes the code in your project. To load it yourself, type `/hyperplot:hyperplot`.

## What it runs and fetches

Nothing. The plugin is Markdown and an icon: no hooks, scripts or servers, and it collects no data. The code Claude writes with it uses hyperplot's scripts and stylesheet, or its Go module. They aren't in the plugin: if your project doesn't have them, Claude asks you before adding them from hyperplot's GitHub repository.

## If something goes wrong

- **The skill doesn't load:** name hyperplot in your request, or type `/hyperplot:hyperplot`.
- **The chart shows but doesn't update properly:** check the page's htmx version. hyperplot needs htmx 4.0.2 or a later 4.x, and doesn't work with htmx 2.
- **A name doesn't exist:** this plugin is for hyperplot 0.20.0. Check which release your project has.
- **Anything else:** [open an issue](https://github.com/ironystock/hx-vibe/issues).

[hyperplot](https://github.com/ironystock/hyperplot) is pre-release. Docs: [hyperplot.vibehyper.media](https://hyperplot.vibehyper.media)
