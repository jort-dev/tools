# Tools

`tools.jort.dev`: small tools that run in the browser. Plain HTML, CSS and JavaScript, no build step, no external scripts or fonts. Only on this server, no GitHub repo. Update this file when something here changes.

- Everything in `site/` is served by nginx from `/srv/tools`. Each tool is a folder (`site/colors/index.html` -> `/colors/`). New tool: also add it to the list in `site/index.html`
- Go live after every change: `publish tools "commit message"`
- Look: the jort.dev home page (white, green `#388e3c`, Merriweather), in `site/style.css`
- `colors`: the whole screen in one color. The color is in the address (`/colors/#ff0000`)
