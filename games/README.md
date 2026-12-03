# Games folder

Drop HTML games here so they show up in the **Games** tab (opened with the `#games` command in any document).

## How to add a game

1. Create a folder: `games/<game-slug>/`
2. Add your game code: `games/<game-slug>/index.html` (a single self-contained HTML file works best).
3. Add an icon: `games/<game-slug>/<game-slug>.svg` (or `icon.svg`). If a file matching the game id exists it is used automatically.
4. Register the game in `app.js` in the `GAMES` list:

```js
const GAMES = [
  { id: "cookie-clicker", name: "Cookie Clicker", folder: "games/cookie-clicker", icon: "games/cookie-clicker/icon.svg" },
  { id: "my-game", name: "My Game", folder: "games/my-game", icon: "games/my-game/my-game.svg" }
];
```

## Notes

- Games run inside a sandboxed iframe, so they can't touch your documents.
- `Cookie Clicker` loads its assets from the `base href` CDN URL included in its HTML, so it needs an internet connection to run.
- Rename the Games tab anytime from the tab menu (Rename).