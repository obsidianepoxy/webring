# webring

A tiny webring toolkit: one JSON file for the members, a CLI to manage them, and a widget that
puts `← prev · random · next →` on any member page.

## Use it

```bash
python3 webring.py init "the small web ring"
python3 webring.py add https://your.site "Your Site" --about "what it is"
python3 webring.py add https://friend.site "Friend" --about "their site"
python3 webring.py list
python3 webring.py check      # fetches each page, looks for the widget
python3 webring.py build      # writes ring.js
```

Then on every member page:

```html
<div data-webring></div>
<script src="ring.js"></script>
```

`ring.js` works out which member the visitor is on (by hostname) and fills in the links. If the
page is not a member it says so, with a link to the first site in the ring.

## Commands

| command | what it does |
| ------- | ------------ |
| `init [name]` | creates `ring.json` |
| `add <url> <name> [--about "…"]` | adds a member |
| `remove <url>` | removes one |
| `list` | prints the ring |
| `check` | fetches every member page and reports missing widgets / dead sites |
| `build` | writes `ring.js` (self-contained, ~1.4 KB) |
| `serve [port]` | serves the current folder, for trying it out |

## What is in the repo

- `webring.py` — the CLI (standard library only)
- `example/` — a two-member ring and the `ring.js` it builds

## License

MIT
