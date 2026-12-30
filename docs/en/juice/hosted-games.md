# Hosted games

A feature that lets you play HTML games placed on the server (such as Scratch games exported with [TurboWarp](https://turbowarp.org/)) on the Misskey Games page.

## Playing

- The games placed on the server are listed under "Misskey Games" in the navigation bar (`/games`). Choosing a game opens that game's page (`/games/<name>`).
- The game's page shows the game's description, who made it, and the controls. With "Fullscreen", you can play with the game filling the whole screen.
- On a game's page, character keys (letters, numbers, and symbols) are used to control the game. Misskey's keyboard shortcuts, such as "S" to open the search, do not work there. After you click text or a button outside the game, the first key press returns you to the game, and later presses reach it.
- You can play even if you are not logged in.

## Saves

- If you are logged in, a game's saves and settings are stored in your account. You can continue where you left off on other devices too.
- When you are not logged in, they are remembered only while the page is open (they are lost when you close the page).
- If you play the same game on two devices at the same time, the one saved later is kept.
- If the save data is too large, it is not saved, and the game's page says so.

## For server admins: adding games

Put the game's files and `juice-game.json` together, as a folder, at `juice-games/<name>/` in the folder where Misskey is installed (the folder that contains `package.json`). About a minute after you put it there, the game is listed on the Misskey Games page (no restart is needed). If there is no `juice-games` folder, nothing is shown.

- `<name>` is used in the URL. Only lowercase ASCII letters, digits, `-`, and `_` can be used, up to 64 characters (the first character must be a letter or digit).
- The `juice-games` folder is not managed by git. Updates do not remove it, but when you move the server, copy it yourself.
- Folders that are symbolic links, and files and folders whose names start with `.`, are not served.

Example `juice-game.json`:

```json
{
	"title": "Game name",
	"description": "Game description",
	"entry": "index.html",
	"thumbnail": "thumbnail.png",
	"width": 480,
	"height": 360,
	"authors": [
		{ "name": "Author", "acct": "@user@example.com" }
	],
	"controls": [
		{ "keys": "← / →", "action": "Move" },
		{ "keys": "Space", "action": "Jump" }
	],
	"order": 0
}
```

| Item | Description |
| --- | --- |
| `title` | The game's name (required) |
| `description` | The game's description |
| `entry` | The HTML file opened first (`index.html` if omitted) |
| `thumbnail` | The image shown in the list. For pixel art, also write `"thumbnailPixelated": true` to have it enlarged without blurring |
| `width`, `height` | The width and height of the game screen (used for the aspect ratio; 16:9 if omitted) |
| `authors` | Who made the game. Besides `name` (required), you can also write `acct` (`@user` or `@user@host`) and `url` |
| `controls` | The controls. List pairs of `keys` (the keys or buttons to press) and `action` (what they do) |
| `order` | The display order (smaller values come first; 0 if omitted) |

### Safety

- Games run inside a sandboxed iframe. The game's code cannot read Misskey login information.
- However, the game itself can communicate with outside servers. **Only add games whose contents you have checked.**

### How saves work

- What the game writes to `localStorage` is stored as its save. `sessionStorage`, IndexedDB, and cookies cannot be used.
- One game can store up to about 260,000 characters, keys and values combined, and up to 1000 items.

### Large files

For large files such as wav files, a brotli-compressed file (`<file name>.br`) is created in the same folder the first time the file is served, and that file is returned from then on. If the user running Misskey cannot write to the game's folder, the file is served without compression.
