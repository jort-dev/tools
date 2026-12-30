# Tools

`tools.jort.dev`: all Jort's simple browser tools. GitHub `jort-dev/tools` (public). Update this file when something here changes.

- **Each tool is one standalone HTML file**: styles, script, font and icon are inside it, no build step, nothing loaded from elsewhere. It also has to work when opened from disk
- `colors.html` -> `tools.jort.dev/colors`. nginx serves the HTML files from `/srv/tools`
- New tool: copy the base styles, icon and font block from `colors.html`, then add it to the list in `index.html` and in `README.md`
- Go live after every change: `publish tools "commit message"` (also pushes)
- Look: the jort.dev home page (white, green `#388e3c`, Merriweather). The font inside only has basic characters: letters, digits, punctuation, `é ë ï`, arrows left and right
- `colors`: the whole screen in one color. The color is in the address (`/colors#ff0000`). It can be downloaded as a PNG in a few sizes or an own size
