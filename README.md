# Saved Map

A clickable concept for finding your saved reels on a map, so the café you saved months ago turns up when you're nearby.

> **Unofficial concept.** This is a student case study made for the Map in App exercise ([mapschool/course #114](https://github.com/mapschool/course/issues/114)). It is not made by, endorsed by or connected to Instagram or Meta. The places, people and numbers are invented, and nothing you do in it is stored.

| Drag the drawer | See what's walkable | Build an outing |
| --- | --- | --- |
| ![Dragging the drawer up and down](docs/drawer.webp) | ![Walking range spreading along the streets](docs/walking-range.webp) | ![Two places becoming a route](docs/build-an-outing.webp) |

## Try it

1. Open the menu, then **Saved**, then **Map**.
2. Drag the map, or swipe the cards.
3. Tap **Walk** to see what's close on foot.
4. Add two places, then **Preview the walk**.

It works on phones and laptops. The live map needs WebGL.

## Run it on your computer

There is nothing to install or build. Serve the folder and open the address it prints:

```sh
python3 -m http.server 8000
```

## What's inside

| Path | What it is |
| --- | --- |
| `index.html`, `style.css` | The page around the phone, and the screen templates |
| `app.js` | Screens, state, map, street routing and motion |
| `data/bengaluru.json` | Streets, buildings, parks, trees and metro for the map |
| `img/` | Photos and still maps |
| `vendor/` | React and MapLibre GL JS |

`app.js` is generated from the design canvas, so large edits are easier to make there.

## Credits

See [CREDITS.md](CREDITS.md).
