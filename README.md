# Big Menus Data

Menu templates for the Big Menus plugin, downloaded with `/bm template download`. Each plugin
version uses the files of one commit of this repository, so changes here reach servers with the
next release.

- `index.json` - list of menus.
- `menus/*.json` - one file per menu.
- `config.json` and `download.txt` - only read by plugin versions before 1.16; newer ones carry
  `pack.json` and the resource pack link inside.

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
| `background` | id from `config.json`; `double_chest` is made for 6 rows; if omitted, the generic chest image for `rows` is used |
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

## Scripts

`"script"` has `open` (when the menu opens), `click` (any slot), `click 4` / `click 0-8` (those slots)
and any other name, which is a function for `run name`. One command per line. `menus/puzzle.json`
is a whole game written this way.

| Command | Does |
| --- | --- |
| `set x 5` | stores a number in a variable (kept while the menu is open) |
| `if ...` / `else` / `end` | condition |
| `for i 0 8` / `end` | loop, both numbers included |
| `repeat 10` / `end`, `while x < 5` / `end` | other loops |
| `run name`, `stop` | calls a function, leaves the current one |
| `put 4 tile 7` | places the item `tile` of `"templates"` with number 7 (`{value}` inside the template) |
| `swap 4 5`, `remove 0-8` | exchanges or deletes items |
| `hide`, `show`, `toggle` `[slots]` | covers or uncovers slots |
| `text 4 Hi` | text on a slot |
| `message`, `command`, `sound`, `open`, `close` | message, command run as the player, sound, other menu, close |

Expressions: `+ - * / %`, `== != < <= > >=`, `and or not`, `slot` (clicked slot, -1 on open),
`random(a,b)`, `abs(a)`, `min(a,b)`, `max(a,b)`, `row(s)`, `col(s)`, `slot(row,col)`,
`value(s)`, `empty(s)`, `hidden(s)`. `{...}` in a command is calculated (`put {i+9} tile {i}`),
`{player}` is the name. Lines starting with `#` are comments.

### Screen, events and the world

| Key / command | Does |
| --- | --- |
| `"screen": {"x": 34, "y": 17, "width": 27, "height": 27}` | a drawing area of 4x4 pixels (at most 40x27) |
| `pixel x y color`, `rect x y w h color`, `clear` | draws; color is `#ff0000` or a number, -1 erases |
| `"tick"` script, `"tick_rate": 10` | runs again every 10 ticks (20 = one second) |
| `after 40 name` | runs the function `name` 40 ticks later, if the menu is still open |
| `"key 1"`...`"key 9"`, `"key f"`, `"key q"` | key pressed with the mouse over a slot |
| `right` | 1 if the last click was a right click |
| `actionbar text` | text above the hotbar |
| `break` | leaves a loop |
| `saved_...` variables | kept per player and menu (`plugins/BigMenus/saved.yml`) |

Functions: `px() py() pz()`, `dirx() dirz()`, `health() food() level()`, `online()`, `time()` (seconds),
`blockcolor(x,z)` and `height(x,z)` (-1 if the chunk is not loaded), `shade(color,percent)`,
`players()`, `playerx(i)`, `playerz(i)` (other players in your world; sneaking, invisible and
spectator players are not listed), `sign(a)`, `width()`, `height_of_screen()`. Numbers can be `0xff0000`.

### Settings and database

`/bm settings` (admins) turns the database module on and off.
The plugin creates `plugins/BigMenus/bigmenus.db` on its own. To use your own MariaDB server instead, set `database.type: mariadb` in `config.yml`. With the database on:

| Script | Does |
| --- | --- |
| `global_...` variables | shared by all players, per menu |
| `top saved_name 5` (`asc`) | chat leaderboard of a saved variable |
| `opens()`, `total_opens()` | times this menu was opened by the player / by anyone |
| `database()` | 1 if the database is connected (works without it) |

### Buttons and images, in any menu

`"close": 0`, `"info": {"slot": 8, "lines": ["&7Help"]}`, `"banner": "TITLE"`,
`"sprites": [{"slot": 10, "image": "slot"}]` and the command `sprite 19 switch_on`.
Images: `close`, `info`, `switch_on`, `switch_off`, `slot` (`none` removes one).
Backgrounds `panel_3` to `panel_6` are chests without slot squares.

Profile buttons are sprites too: `settings_button`, `items_button`, `statistics_button` and `trophy_button` (two slots wide). The profile has no background image: it is `panel_5` + `banner` + a box painted with `screen`.

Every menu uses the Big Menus image of its size by default (`bigmenus_9` to `bigmenus_54`, PNGs `BigMenus/bigmenus_<slots>_gui.png` in the textures repo).
