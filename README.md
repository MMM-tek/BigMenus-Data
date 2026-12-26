# Big Menus Data

Public configuration files for the Big Menus plugin. The plugin downloads them at
startup and on `/bmenu reload` (GitHub can take a few minutes to serve new changes).

- `config.json` - space characters and background images.
- `index.json` - list of menus.
- `download.txt` - URL of the resource pack.
- `menus/*.json` - one file per menu.

## config.json
| Key | Meaning |
|---|---|
| `covers` | six characters of the pack font, one per row, that draw the slot cover |
| `spaces` | pixels -> character. Must match the `space` provider in BigMenusTextures. The plugin adds them up to get any offset. |
| `backgrounds.<id>.char` | character of the image in the pack font |
| `backgrounds.<id>.width` | visible width of the image in pixels |
| `backgrounds.<id>.title_center` | if set, titles are centred on this pixel (88 = middle) |
| `backgrounds.<id>.x` | horizontal offset in pixels (-8 = aligned with the chest) |

Vertical position is `ascent` in `assets/minecraft/font/default.json` (BigMenusTextures).

`generic_1` to `generic_6` are also used by the plugin for chests, ender chests and barrels.

## Menu
| Key | Meaning |
|---|---|
| `title` | title, with `&` color codes |
| `rows` | 1-6 |
| `background` | id from `config.json`; `cofre_doble` is made for 6 rows; if omitted, the generic chest image for `rows` is used |
| `title_x` | moves the title text, in pixels |
| `covers` | list of slots whose square is hidden; an item in that slot is drawn on top |
| `open_sound` | sound played on open |
| `command` | command (or list) that opens the menu, e.g. `"profile"`; `/profile <player>` shows another player |
| `permission` | permission needed for `command` |
| `head` / `status` | `{"x": 13}`: face and online/offline dot of the player; `{target}` and `{status}` work in the menu |
| `texts` with `x`, `y` | `{"x": 88, "y": 46, "center": true, "text": "Hi"}`: text at a pixel; `y` is 22, 40, 58, 76, 94, 112 or one of `text_y` in config.json |
| `script` | commands run on open or click, see below |
| `toasts` | list of slots drawn as a panel with `toast_1`-`toast_9`; use blocks of at least 2x2 |
| `texts` | list of `{"slot": n, "text": "&e100$"}`, written with the Minecraft letters |
| `fill` | item used in empty slots |
| `items` | list of items |

Item: `slot` (0 to rows*9-1) or `slots` (list), `material` (`NOP` = invisible cover),
`name`, `lore`, `amount`, `glow`, `model` (item model id, e.g. `bigmenus:nop`),
`hide_tooltip`, `actions`.

Actions: `command` (run by the player, without `/`), `message`, `sound`, `open` (another menu), `close`.
`{player}` is replaced in `value`. Commands never run from the console.

## Script
```json
"script": {
  "open": ["text 4 &eHello"],
  "click": ["toggle"],
  "click 22": ["text 4 &a{slot}", "sound entity.experience_orb.pickup"],
  "click 45-53": ["message &7Bottom row, {player}"]
}
```
On a click, `click <slots>` wins, then the item's `actions`, then `click`.

| Command | Effect |
|---|---|
| `toggle` / `hide` / `show` `[slots]` | without slots, the clicked one. Slots: `4`, `0-8`, `1,2,3`, `all` |
| `text <slot> <text>` | writes text on a slot; without text, removes it |
| `message <text>` | chat message |
| `command <command>` | run by the player, without `/` |
| `sound <sound>` | plays a sound |
| `open <menu>` / `close` | changes or closes the menu |

`{player}` and `{slot}` are replaced.
