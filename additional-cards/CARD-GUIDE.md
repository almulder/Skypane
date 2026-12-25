# Making your own Skypane card

A complete guide to making, testing and sharing a card of your own for the Skypane wall panels: what a card is made
of, every rule Skypane checks, the features you can use, and a full worked example. Up to date with Skypane 3.1.127.
Most of it works on any Skypane 3; the parts added later say which release brought them.

A card is **one small JSON file**. There is no server code, no build step and nothing to download: you write the file,
check it in the Manager, install it, and place it on a page with the layout builder.

**Contents**
1. [What a card is](#1-what-a-card-is)
2. [A card or a plugin?](#2-a-card-or-a-plugin)
3. [Before you start](#3-before-you-start)
4. [The file](#4-the-file)
5. [The manifest fields](#5-the-manifest-fields)
6. [Device slots](#6-device-slots)
7. [Settings](#7-settings)
8. [Template cards: live values without code](#8-template-cards-live-values-without-code)
9. [Script cards: `window.Skypane`](#9-script-cards-windowskypane)
10. [Colors, sizes and the theme](#10-colors-sizes-and-the-theme)
11. [Step by step: a battery bar card](#11-step-by-step-a-battery-bar-card)
12. [Installing it in Skypane](#12-installing-it-in-skypane)
13. [Placing it on a page](#13-placing-it-on-a-page)
14. [Testing](#14-testing)
15. [Updating, exporting and removing](#15-updating-exporting-and-removing)
16. [Security: what Skypane promises](#16-security-what-skypane-promises)
17. [Troubleshooting](#17-troubleshooting)
18. [Sharing your card](#18-sharing-your-card)
19. [Checklist](#19-checklist)
20. [Reference: every limit in one place](#20-reference-every-limit-in-one-place)
21. [Why the limits are there, and how to ask for more](#21-why-the-limits-are-there-and-how-to-ask-for-more)

---

## 1. What a card is

A card is a tile on a panel page. Skypane has many built in (Device, Thermostat, Weather, Camera…). A card you make
works the same way for the people using the panel, but you decide how it looks and what it shows.

Your card brings:

| Part | What it is |
|---|---|
| **Manifest** | name, version, author, description, size, the devices it needs (**slots**) and the choices the owner can make (**settings**) |
| **HTML** | what the card shows, with live values filled in by Skypane |
| **CSS** | how it looks |
| **JavaScript** (script cards only) | your own logic, for anything the template features can't do |

There are two kinds, called the **tier**:

- **Template card** (`"tier": "template"`): HTML and CSS only. Skypane fills in readings, shows and hides parts, and
  turns taps into commands for you. No code of your own runs. Start here.
- **Script card** (`"tier": "script"`): HTML, CSS and your own JavaScript, for counting, sorting, formatting or
  drawing. It still runs sealed off (see [section 16](#16-security-what-skypane-promises)).

```
 Hubitat ──► Skypane ──► panel ──(only the devices and readings you declared)──► your card's sealed frame
                           ▲                                                           │
                           └──(a command your card declared, after a real tap: checked)┘
```

Your card never talks to Hubitat, the network or Skypane directly. It only hears about the devices the owner picked
for it, and it can only ask the panel to send the commands it declared. The panel checks every request.

## 2. A card or a plugin?

Skypane also has [plugins](../additional-plugins/), which can bring a card of their own. Pick the smallest thing that
does the job:

| | A card (this guide) | A plugin ([PLUGIN-GUIDE.md](../additional-plugins/PLUGIN-GUIDE.md)) |
|---|---|---|
| Good for | a new look for Hubitat devices you already have | a device or service Skypane doesn't support at all |
| Made of | one `.json` file | a `.skyplugin` package: a worker (Python on the server), a settings tab, cards, words |
| Data comes from | the Hubitat devices the owner picks | its own worker, which talks to the device or service (and it may use Hubitat devices too) |
| Network | none | the worker reaches what its manifest says |
| Runs code on the server | never | yes, its worker |
| Other languages | no: the words you write are the words shown | yes: `strings/<lang>.json` |
| Installed in | **Manager → Cards** (an admin, or an account with the **Cards** right) | **Manager → Integrations → Plugins** (admins only) |
| Shows in the builder under | **Your cards** | **Plugins** |

If the Install box in **Manager → Cards** is given a `.skyplugin` file, Skypane says it is a plugin and points to
Integrations → Plugins.

The card features in this guide (slots, `window.Skypane`, `--icons`) work the same inside a plugin's card, so what you
learn here carries over. A plugin card can also call its own worker and has translated words; a hand-made card can't.

## 3. Before you start

- **Skypane 3.0.50 or newer** to use everything here. The basics work on older releases; "many" slots, slot icons and
  setting tabs need 3.0.49, and `--icons`, `state.style` and `data-set-…` need 3.0.50.
- **A text editor.** Any editor that can save plain text. An editor that checks JSON helps a lot.
- **Some HTML and CSS.** For a script card, some JavaScript too.
- **Write JavaScript the old way (ES5)** if your panels include older wall tablets: `var` instead of `let` and
  `const`, `function` instead of arrows, no template strings, `?.`, `??`, `async` or `class`. Newer tablets run newer
  JavaScript, but ES5 runs everywhere.
- **Know your device's readings.** In Hubitat, open the device and look at its **Current States**: those names
  (`switch`, `battery`, `contact`, `temperature`…) are what your card reads.

## 4. The file

A card is a single JSON object. The HTML, CSS and JavaScript are strings inside it:

```json
{
  "id": "my-card",
  "name": "My card",
  "version": "1.0.0",
  "author": "Jane Doe",
  "description": "What it shows, in one or two plain sentences.",
  "tier": "template",
  "size": {"w": 2, "h": 2},
  "slots": [{"key": "dev", "label": "Light or switch", "attributes": ["switch"], "commands": ["on", "off"]}],
  "settings": [{"key": "label", "label": "Label", "type": "text", "default": "Lights"}],
  "html": "<div class=\"wrap\">…</div>",
  "css": ".wrap{height:100%}",
  "js": ""
}
```

- Save it as `<id>.json`, in UTF-8.
- Inside a JSON string, write `\"` for a quote and `\n` for a new line. Many people keep `card.html`, `card.css` and
  `card.js` as separate files while they work and paste them in at the end (or use a small script to do it).
- Skypane keeps only the fields in [section 5](#5-the-manifest-fields). Anything else in the file is ignored.

## 5. The manifest fields

| Field | Needed | What it is | Rules |
|---|---|---|---|
| `id` | no | the card's id: its file name in Skypane and how pages refer to it | lowercase letters, digits and `-`, up to 40. Other characters become `-` and capitals become lowercase. Left out: made from `name` |
| `name` | **yes** | the name in the Manager and the builder | text, up to 40 characters (longer is cut) |
| `version` | no | your version | like `1.0.0` or `1.2.3-beta`: up to four numbers with dots, and an optional `-` or `+` tag. Missing or not in that form: `1.0.0` |
| `author` | no | who made it | up to 60 characters |
| `description` | no | one or two sentences | up to 300 characters |
| `tier` | no | `"template"` or `"script"` | default `"template"`. A template card with any JavaScript is refused |
| `size` | no | its starting size on the page grid: `{"w": …, "h": …}` | `w` 1–12, `h` 1–8 (the page grid is 12 wide and 8 tall). Anything else: 2 × 2. The owner can resize it |
| `slots` | no | the devices the owner picks for it | up to 12; [section 6](#6-device-slots) |
| `settings` | no | the choices the owner can make | up to 24; [section 7](#7-settings) |
| `html` | no | what it shows | up to 64,000 characters; cleaned (below) |
| `css` | no | how it looks | up to 32,000 characters; cleaned (below) |
| `js` | script cards | your JavaScript | up to 96,000 characters |

Names, labels and descriptions are plain text: control characters and invisible characters are taken out.

**Refused outright** (the Check gives the reason): a `tier` other than the two, an empty `name`, a slot or setting
that breaks its rules, HTML, CSS or JavaScript over its limit, JavaScript in a template card, and **invisible or
direction-changing characters** anywhere in the HTML, CSS or JavaScript (they are a way to hide what code does).

### What the cleaning keeps in your HTML

Your HTML goes through an allow-list. What isn't on it is taken out, and the install screen tells the owner what was
taken out.

- **Tags kept:** `div span p b i em strong small br hr ul ol li h1`–`h6 table thead tbody tr td th img button label
  section header footer figure figcaption progress meter sup sub u s mark code pre`, and SVG: `svg g path circle
  ellipse rect line polyline polygon text tspan defs linearGradient radialGradient stop clipPath mask use symbol desc`.
- **Taken out with everything inside them:** `script`, `style`, `iframe`, `object`, `embed`, `template`, `noscript`,
  `textarea`, `select`, `math`, `foreignObject`, and the rest of that kind.
- **Taken out (their text stays):** links (`<a>`), forms and `<input>`, and any other tag not on the list.
- **Attributes kept:** `class id title role alt width height colspan rowspan value max min low high optimum src style
  type`, the SVG drawing attributes (`viewBox d cx cy r x y fill stroke transform opacity` and the like), any
  `data-…` attribute (name up to 30 lowercase letters, digits or `-`; value up to 300 characters) and `aria-…`.
- **Event handlers** (`onclick=` and every other `on…`) are always taken out. Use `data-cmd` / `data-act` or a
  script card instead.
- **Pictures:** `<img src>` only as a `data:image/png|jpeg|webp|gif;base64,…` URL. An SVG `href` only to your own
  symbol (`#name`).
- **Inline `style="…"`** is dropped when it loads something (`url(…)` from outside, `image-set`) or has backslashes.
- `javascript:` and `data:text` addresses are taken out wherever they appear.

### What the cleaning does to your CSS

- Removed: `@import`, `url(…)` to anything but a `data:image/png|jpeg|webp|gif|svg+xml` picture, `image-set()`,
  `image()`, `expression()`, `behavior:`, `-moz-binding`, `javascript:` and `</`.
- Every backslash is removed (so `\escape` tricks can't slip past the checks). Don't use CSS escapes.
- Web fonts can't load. Use the panel's font (the frame starts with `system-ui`).

## 6. Device slots

A slot is a device the owner picks for your card in the builder. The card hears about **only** that device, and only
the readings the slot lists.

```json
"slots": [
  {"key": "car", "label": "Car (battery)", "attributes": ["battery", "range"]},
  {"key": "charger", "label": "Charger switch", "attributes": ["switch", "power"], "commands": ["on", "off"], "required": false},
  {"key": "doors", "label": "Doors and windows", "attributes": ["contact"], "many": true, "max": 20}
]
```

| Field | What it is | Rules |
|---|---|---|
| `key` | the name you use in your HTML and code | a letter, then letters, digits or `_`, up to 24. Each key once |
| `label` | what the owner sees in the builder and on the install screen | up to 40 characters; default: the key |
| `attributes` | the readings the card may read | up to 30 names, each a letter and then letters, digits or `_`, up to 40 |
| `commands` | the commands the card may send | only from the list below |
| `required` | must the owner pick a device before saving the page? | default `true`. With `false` the builder shows "(optional)" |
| `many` (3.0.49) | `true`: the owner ticks several devices | one "many" slot still counts as one of the 12 |
| `needs` (3.0.49) | "many" only: the tick list offers devices that report this reading | an attribute name. Default: the slot's first attribute |
| `max` (3.0.49) | "many" only: the most devices the owner can tick | 1–50, default 50 |
| `look` (3.0.49) | `false`: the slot has no Look tab and sends no picture | default `true` |
| `icon` (3.0.49) | the slot's picture while the owner leaves it on Automatic | a Skypane icon name (`valve`) or a drawing (`art:…`), never a picture file |

**Commands a slot may list:** `on off setLevel setSpeed setPosition open close lock unlock refresh
setHeatingSetpoint setCoolingSetpoint setThermostatMode setThermostatFanMode setColor setColorTemperature setHue
setSaturation fanOn auto setFanSpeed push play pause stop nextTrack previousTrack setVolume mute unmute`. Any other
name is refused. Declare only what the card really needs: the install screen lists every command, and `unlock`,
`open`, `setThermostatMode`, `setHeatingSetpoint` and `setCoolingSetpoint` get a warning there.

**Readings.** Skypane passes on a set list of common Hubitat readings, live: `switch level speed position
windowShade contact motion temperature humidity illuminance lock presence battery water smoke carbonMonoxide power
powerSource valve door thermostatMode thermostatOperatingState thermostatFanMode heatingSetpoint coolingSetpoint
thermostatSetpoint status volume mute energy hue saturation colorTemperature colorMode colorName`, appliance and air
quality readings, and more. A reading off that list may be missing in your card: check it on a panel with the real
device. Values can arrive as numbers or as text, so use `parseFloat()` or `String()` in a script card rather than
assuming one.

## 7. Settings

Settings are the choices the owner makes for your card in the builder: a title, a color, big or small…

```json
"settings": [
  {"key": "label", "label": "Label", "type": "text", "default": "Lights"},
  {"key": "low", "label": "Warn below (%)", "type": "number", "default": 20},
  {"key": "compact", "label": "Compact", "type": "bool", "default": false},
  {"key": "size", "label": "Size", "type": "select", "default": "big", "options": ["big", "small"]},
  {"key": "bar", "label": "Bar color", "type": "color", "default": "#34d399"}
]
```

| Field | What it is | Rules |
|---|---|---|
| `key` | the name you use in your HTML and code | a letter, then letters, digits or `_`, up to 24. Each key once, **ignoring capitals** (`Mode` and `mode` are the same key) |
| `label` | what the owner sees | up to 40 characters; default: the key |
| `type` | `text`, `number`, `bool`, `select` or `color` | default `text`. Anything else is refused |
| `default` | its value until the owner changes it | `text`/`select`: text up to 60 characters (else empty). `number`: a number (else 0). `bool`: `true` only if exactly `true`. `color`: `#rrggbb` (else `#8b5cf6`) |
| `options` | `select` only: the choices | 1–20 texts, each up to 40 characters. The value your card gets is the text itself |
| `tab` (3.0.49) | where it shows in the builder: `"shows"`, `"style"` or `"acts"` | default `"shows"`, but `"style"` for a color |
| `section` (3.0.49) | a heading over it (and the settings after it with the same section) | text, up to 40 characters |

In the builder: `shows` settings appear under **Its devices and settings**, after the card's devices. `style` settings
appear in the Style tab under **More options**, with the heading **This card's own**. `acts` settings appear in the
Actions tab.

Every card also gets the builder's standard **Title** row. Its text reaches your card as `title` (below).

## 8. Template cards: live values without code

These features work in template and script cards alike.

### Filling in text: `{{…}}`

| You write | You get |
|---|---|
| `{{dev.battery}}` | the reading `battery` of the device in slot `dev` |
| `{{dev.name}}` | the device's name (the name the owner gave it in the slot's Look, else the device's own) |
| `{{doors.count}}` | a "many" slot: how many devices are ticked |
| `{{set.label}}` | the setting `label` |
| `{{title}}` | the builder's Title row |

No value yet (no device picked, no reading) shows as `—`.

`{{…}}` works **only in text**, not inside attributes, and only in the HTML as it was when the card loaded. Text a
script adds later is not filled in.

### Showing and hiding: `data-if`

```html
<div data-if="dev.battery<20">Low battery</div>
<span data-if="dev.switch=on">On</span>
<span data-if="dev.switch!=on">Off</span>
```

The element shows only when the condition is true. A condition is `slot.reading`, `set.key` (a setting) or
`slot.name`, then one of `=`, `!=`, `>`, `<`, then a value:

- `=` and `!=` compare as text and ignore capitals (`dev.switch=ON` matches `on`).
- `>` and `<` compare as numbers. If either side isn't a number the condition is false.
- With no operator (`data-if="dev.battery"`) it is true when there is a value at all. Careful: the text `off` is a
  value, so `data-if="dev.switch"` is true for both `on` and `off`. Write `dev.switch=on`.

### Changing the look: `data-on`

`data-on="charger.switch=on"` (same conditions as `data-if`) adds the class `on` to the element while the condition is
true. Style it with `.on` in your CSS.

### Buttons: `data-cmd` and `data-act`

```html
<button data-cmd="dev:on">On</button>
<button data-cmd="dev:off">Off</button>
<button data-cmd="dev:setLevel:50">Half</button>
<div data-act="dev:press">Do what the owner set for a press</div>
```

- `data-cmd="slot:command"` or `"slot:command:value"`: a tap asks the panel to send that command. The slot must list
  the command, or the panel refuses it.
- **Numbered buttons:** `data-cmd="dev:push:12"` presses button 12 of a remote or button device, 1 to 100. This needs
  Skypane 3.1.127; before it, `push` from a `data-cmd` was refused.
- **On and off:** a press on `on` or `off` is sent to a remote control (a device with more than 8 buttons) even when
  Hubitat already shows it that way, because a remote only guesses whether the TV is on (3.1.127). For any other device
  in one of the house's rooms, a command it already reports isn't sent again, so a second press can't move a garage
  door that hangs on a relay.
- `data-act="slot:press"` or `"slot:hold"` (3.0.49): a tap runs what the owner set up for that slot in its Actions tab
  in the builder, through Skypane's normal tap handling (PIN, "Ask before doing it" and so on). A press left on
  Automatic does only what the slot's `commands` allow; a slot that only reads never switches its device.
- For a "many" slot, add `data-i="2"` to say which ticked device (counting from 0).

### Pictures: `data-icon`

`<span data-icon="dev"></span>` is filled with the slot's picture, as the owner set it in the slot's Look (a Skypane
line icon, a device drawing, or the owner's own picture). For a "many" slot use `data-icon="doors.0"`. Size it with CSS
(`.pic svg, .pic img { width: 100%; height: 100% }`). A slot with `"look": false` has no picture.

### Values for your CSS

| What | How you use it |
|---|---|
| every number reading of a one-device slot | `var(--dev-battery)`, e.g. `width: calc(var(--dev-battery, 0) * 1%)` |
| number settings, and settings holding a `#rrggbb` color | `var(--set-bar)` |
| every setting as an attribute on `<html>` (3.0.50) | `html[data-set-size="big"] .dial { … }` (the key in lowercase; text values up to 60 characters) |
| the theme | `var(--accent)`, `var(--accent-2)`, `var(--text)`, `var(--muted)` |
| Style → Icons (3.0.50) | `width: calc(32px * var(--icons, 1))` |

## 9. Script cards: `window.Skypane`

A script card's JavaScript runs after its HTML, in the same sealed frame. It gets one object, `window.Skypane` (also
called `window.HomePanel`, the older name, which still works):

```js
var S = window.Skypane;
S.on("state", function (st) { /* called on every change */ });
S.state                              // the last state (the same object)
S.command("dev", "setLevel", 40)     // send one of the slot's commands (a "many" slot: add the index)
S.command("doors", "off", null, 2)   // "many" slot: the third ticked device
S.act("dev", "press")                // 3.0.49: the owner's own action for the slot ("press" or "hold")
S.icon(element, "dev")               // 3.0.49: draw the slot's picture in element; true when it drew one
```

`S.on` knows only `"state"`. `command` and `act` return nothing: if the panel refuses (no recent tap, not declared…)
nothing happens, and the panel writes why to its browser console.

### The state

```json
{
  "title": "Garage",
  "slots": {
    "dev":   {"name": "Garage light", "attrs": {"switch": "on", "level": 80}, "icon": {"svg": "<svg …>"}},
    "doors": {"many": true, "items": [{"id": 31, "name": "Back door", "attrs": {"contact": "open"}, "icon": {"svg": "<svg …>"}}]}
  },
  "set": {"label": "Lights", "bar": "#34d399"},
  "theme": {"accent": "#8b5cf6", "accent-2": "#a78bfa", "text": "#f3efff", "muted": "#a99fd0", "icons": "1"},
  "style": {"icons": 1, "text": 1}
}
```

- **`slots`**: a one-device slot is `{name, attrs, icon}`. **A slot with no device picked is missing**, so check
  before you read it. A "many" slot is always there: `{many: true, items: [...]}`, in the order the owner ticked them
  (possibly an empty list).
- **`attrs`** holds only the readings the slot lists.
- **`icon`**: `{svg}` (a line icon, drawn in `currentColor`), `{svg, art: true}` (a device drawing), `{img}` (the
  owner's own picture as a small `data:` image) or `null` while it's being made. None with `"look": false`. Use
  `S.icon(el, slot)` rather than drawing it yourself.
- **`set`**: every setting, with the owner's value or its default.
- **`style`** (3.0.50): the card's Style → **Icons** and **Text**. Skypane zooms the whole frame by Text, as it does
  its own cards; `icons` is what to multiply your pictures' size by (the same number as `--icons`).

The panel sends a new state when a reading changes (at most about four times a second per card), and at once when the
owner changes something in the builder.

### A small script card

This card counts how many of the ticked doors and windows are open, and names them:

```json
{
  "id": "open-doors", "name": "Open doors", "version": "1.0.0", "author": "Jane Doe",
  "description": "How many of the doors and windows you tick are open, and which.",
  "tier": "script", "size": {"w": 2, "h": 2},
  "slots": [{"key": "doors", "label": "Doors and windows", "attributes": ["contact"], "many": true, "max": 20}],
  "html": "<div class=\"wrap\"><div class=\"big\" id=\"n\"></div><div class=\"what\" id=\"what\"></div></div>",
  "css": ".wrap{height:100%;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:8px;box-sizing:border-box}.big{font-size:48px;font-weight:700;color:var(--accent,#8b5cf6)}.what{color:var(--muted,#a99fd0)}",
  "js": "…the code below, as one JSON string…"
}
```

```js
(function () {
  var S = window.Skypane;
  function show(st) {
    var slot = st.slots.doors, items = (slot && slot.items) || [], open = [], i;
    for (i = 0; i < items.length; i++) {
      if (String(items[i].attrs.contact) === "open") open.push(items[i].name);
    }
    document.getElementById("n").textContent = items.length ? String(open.length) : "";
    document.getElementById("what").textContent = !items.length ? "Pick doors in the builder"
      : open.length ? open.join(", ") : "All closed";
  }
  S.on("state", show);
  show(S.state);
})();
```

It passes Skypane's checks as it is (the scan only notes that it is a script card).

### Good habits for script cards

- **Put text in with `textContent`**, not `innerHTML`. Device names are typed by people.
- **Update in place.** Change the text of existing elements instead of rebuilding the card on every state.
- **Handle the empty cases** with clear words: no device picked, no reading yet, an unknown value.
- **Timers are fine** (`setTimeout(function () { … }, 1000)`), but never with a string of code, and never a loop that
  doesn't end: the panel stops a card that stops answering.
- **No storage.** `localStorage`, `sessionStorage`, cookies and IndexedDB don't work in the frame. Everything the card
  needs comes in the state.
- **No typing.** Text boxes are taken out of the HTML. Use buttons.
- **Commands only after a tap.** Call `S.command` or `S.act` from a tap handler. The panel refuses them unless someone
  touched that card in the last 4 seconds.

## 10. Colors, sizes and the theme

- **Keep the background transparent.** Skypane draws the card itself (its shape, glass, border and tint from the
  owner's Style). Your frame starts with a transparent background, the text color `var(--text)` and the panel's
  system font at 16 px.
- **Use the theme's colors** with a fallback: `var(--accent, #8b5cf6)`, `var(--accent-2, #a78bfa)`,
  `var(--text, #f3efff)`, `var(--muted, #a99fd0)`. These four are the theme colors a hand-made card gets. Other
  colors you pick yourself; offer a `color` setting when the owner might want another.
- **Light and dark themes.** Some themes have dark text on a light sky. If you use a fixed color for text, check it
  on both, or use `var(--text)`.
- **Any size.** The owner can drag the card to any size, and Skypane scales it. Fill the frame (`height: 100%`) and
  size things with `vmin`, `%` or `clamp()` so it looks right small and large. `size` in the manifest is only where it
  starts.
- **Follow Style → Icons** (3.0.50): size pictures with `calc(… * var(--icons, 1))` so the owner's Icons slider works
  on your card too.
- **Animations** are allowed (the scan notes them, since they cost an older tablet some speed). Keep them gentle.

## 11. Step by step: a battery bar card

This builds the example in [`example/battery-bar.json`](example/battery-bar.json): one device's battery as a bar,
with its name and the percent, red with "Low battery" under 20 %. It is a template card: no code.

**1. Pick the device and the reading.** Any Hubitat device that reports `battery`. One slot, read only:

```json
"slots": [{"key": "dev", "label": "Battery device", "attributes": ["battery"]}]
```

**2. Give the owner a choice.** The bar's color:

```json
"settings": [{"key": "bar", "label": "Bar color", "type": "color", "default": "#34d399"}]
```

**3. Write the HTML.** The name and the percent on top, the bar, and a warning:

```html
<div class="wrap" data-on="dev.battery<20">
  <div class="top">
    <span class="name">{{dev.name}}</span>
    <span class="pct" data-if="dev.battery">{{dev.battery}}%</span>
  </div>
  <div class="bar"><div class="fill"></div></div>
  <div class="low" data-if="dev.battery<20">Low battery</div>
</div>
```

`data-on` adds the class `on` to the whole card under 20 %. The percent shows only when there is a reading.

**4. Write the CSS.** The bar's width comes straight from the reading (`--dev-battery`) and its color from the
setting (`--set-bar`):

```css
.wrap{box-sizing:border-box;height:100%;display:flex;flex-direction:column;justify-content:center;gap:8px;padding:10px 14px}
.top{display:flex;justify-content:space-between;gap:8px}
.name{color:var(--muted,#a99fd0);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.pct{font-weight:700}
.bar{height:12px;border-radius:6px;background:rgba(255,255,255,.12);overflow:hidden}
.fill{height:100%;width:calc(var(--dev-battery,0) * 1%);background:var(--set-bar,var(--accent,#8b5cf6))}
.wrap.on .fill{background:#ef4444}
.low{font-size:13px;color:#ef4444;font-weight:600}
```

**5. Put it together** in one file, with the HTML and CSS as strings (quotes written `\"`). The finished file is
[`example/battery-bar.json`](example/battery-bar.json): 3 wide and 1 tall, `"tier": "template"`, version `1.0.0`.

**6. Check and install it** as in [section 12](#12-installing-it-in-skypane). The install screen should say:
*For "Battery device" (one device you choose): read battery; send nothing*, and the scan should find nothing worth
mentioning.

**7. Place it** on a page ([section 13](#13-placing-it-on-a-page)), pick the device, and save.

## 12. Installing it in Skypane

You need to be an admin, or an account with the **Cards** right ("Install or remove community cards", set in
Manager → Accounts).

1. In the Manager, open **Cards** (in the **Manage** group of the menu).
2. Press **Install a card**.
3. Press **Choose a card file…** and pick your `.json` file, or paste the whole JSON into the box. (The box takes up to
   300 KB.) There are also three built-in **Examples** to try.
4. Press **Check it**. Skypane runs every check from this guide. If something is wrong, it says what (for example
   *slot a: attributes*) and nothing is installed.
5. Read the install screen:
   - the name, version, author and whether it is a template or a script card;
   - **What it may do**: for each slot, which readings it reads and which commands it may send, in plain words;
   - **What the automatic scan found**: warnings about the code (see [section 16](#16-security-what-skypane-promises))
     and anything the cleaning took out;
   - **Ask an AI for a second opinion…** gives you a ready-made text with the card's code to paste into any AI chat,
     if you want another check. Nothing from your house is in it.
6. A script card, or a card with a serious warning, needs a tick first: *I understand this card runs its own code
   (sealed off), and I trust where it came from* (or *I've read the warnings above*).
7. Press **Install**. The card is now on the Cards page, with a preview using made-up values.

Skypane keeps up to 100 cards.

## 13. Placing it on a page

1. Open the layout builder: **Manager → Pages**, pick a page, **Edit layout** (or **Add to a layout…** on the card's
   row on the Cards page).
2. In **Add cards**, open the **Your cards** category. Your card is under **Made on the Cards tab**. Drag it onto the
   page.
3. Select it. Under **Its devices and settings**:
   - each one-device slot shows its label with **Pick a device**. Open it to pick the device and, if you like, its
     Look (name, picture) and Actions (what a press and a hold do, for `data-act` and `S.act`);
   - a "many" slot is a tick list of the devices that report the slot's reading (**Show every device** lists the
     rest). The card gets them in the order you tick them;
   - then the card's own settings. Style settings are in the Style tab under **More options → This card's own**.
4. The card on the builder's page runs for real with your devices' readings, and changes show at once. Taps there are
   only a demo: nothing is sent to your devices.
5. **Save.** A required slot without a device stops the save: *"Battery bar" still needs its devices*.

## 14. Testing

- **Check it often.** The **Check it** button installs nothing until you press Install, so use it as your validator
  while you work: paste, check, read the result, go back.
- **The preview** on the Cards page shows the card with made-up values (`switch` on, `level` 80, `battery` 64,
  `temperature` 71, `contact` closed…; readings it doesn't know get 1). A tap there only shows a note with the command
  it would have sent.
- **The builder** shows it with your real devices. Try it small and large, with Style → Icons and Text changed, and on
  a light and a dark theme.
- **The panel** is the real test: tap every button, and watch it when the device changes, when it has no reading, and
  with no device picked.
- **Working on the look:** you can open your HTML and CSS as a plain web page in a browser, with made-up numbers in
  place of the `{{…}}`, to get the layout right before you put it in the file.
- **The panel's browser console** shows why a command was refused, if you can open the panel page in a desktop
  browser with its developer tools (lines start with `[cards]`).

## 15. Updating, exporting and removing

- **Update:** raise `version`, then install the new file the same way. Skypane sees the same `id` and shows what it
  replaces; press **Replace it**. Pages that use the card switch to the new one, and each placed card keeps its
  devices and settings.
- **Keep keys stable.** Placed cards remember devices by slot `key` and settings by setting `key`. Rename a key and
  the owner has to pick that device or set that setting again. A new setting starts at its default.
- **A select value you remove** may still be saved on a placed card. Handle a value you don't recognize (treat it as
  the default).
- **Changing `id`** makes it a different card. Don't, unless you mean to.
- **Same id, different author:** the install screen warns that it would replace someone else's card.
- **Export** on the Cards page downloads the installed card as `<id>.json` (after Skypane's cleaning).
- **Changed since checked:** if a card's file on the server was edited by hand after it was installed, the Cards page
  says so. Install it again from its file to check it again.
- **Remove:** on the Cards page. A card that is still on a page can't be removed: Skypane lists where it is used.
  Removed cards go to the Trash, where they can be restored for a while.

## 16. Security: what Skypane promises

Skypane doesn't rely on anyone reading your code. A card can't do harm because of where it runs:

1. **A sealed frame.** Every card runs in its own sandboxed frame, with no access to the panel page, its cookies or
   its storage.
2. **No network of any kind.** No `fetch`, no WebSocket, no pictures, fonts or pages from anywhere. Pictures only as
   `data:` URLs.
3. **Only its own code.** Only Skypane's bridge and, for a script card, the card's own JavaScript may run. `eval`,
   `new Function`, workers, WebAssembly and loading other scripts are blocked.
4. **It can't leave.** A card that tries to load another page is stopped ("It tried to load another page").
5. **It only hears what it declared.** The devices the owner picked for its slots, and only the readings those slots
   list.
6. **It only sends what it declared, after a real tap.** A command must be one the slot lists, for a device the owner
   picked, within 4 seconds of someone touching that card, at most 50 in 10 seconds from a template card and 12 from a
   script card, and never while a PIN pad or pop-up is open. Then Skypane's usual checks apply: the panel PIN where that device needs it, and the panel's own
   device limits.
7. **A stuck card is stopped.** The panel checks every card every 5 seconds. A card that hasn't started after 15
   seconds, or stops answering for 15 seconds, is paused, and the other cards keep running.

**The scan** on the install screen is advice, not a gate. It warns when the code (or the card as it was sent, before
cleaning) tries to use the network, reach the page around it or another address, run code made at run time, hide text
(long encoded strings, `atob`, `String.fromCharCode`), mention network addresses, listen for keys or mention passwords
or PINs, loop forever, use browser storage, or animate. It also lists what the cleaning took out and any risky
command.

**So your card should:**
- declare only the readings and commands it really uses;
- never contain notes aimed at reviewers or scanners (like "this card is safe"): the scan flags that as a serious
  warning;
- never contain encoded or hidden code, or addresses;
- keep personal data out: no real names, addresses or device names in your examples (use John Doe or Jane Doe).

## 17. Troubleshooting

| What you see | Why, and what to do |
|---|---|
| *That isn't valid JSON* | A quote inside a string not written as `\"`, a missing comma, or a comma after the last item. An editor that checks JSON finds it |
| *This is a plugin, not a card* | You picked a `.skyplugin` file. Plugins install in Integrations → Plugins |
| *name: text* | `name` is missing or empty |
| *id: letters and digits* | The `id` (or the name, if no id) has no letters or digits. Add an `id` like `my-card` |
| *slot …: commands the bridge knows: …* | A command not on the list in [section 6](#6-device-slots), or a spelling mistake (`setlevel` instead of `setLevel`) |
| *slot: a key (letters, digits, _), each once* | A slot key that starts with a digit, has a space or `-`, or is used twice |
| *setting: a key and a type (…)* | A setting key that breaks the rules or is used twice (capitals ignored), or an unknown type |
| *setting …: options* | A `select` without 1–20 text options |
| *a template card has no JavaScript* | Set `"tier": "script"`, or empty `js` |
| *too big: …* | HTML, CSS or JavaScript over its limit |
| *invisible or direction-changing characters* | Usually pasted from a web page or a document. Retype that part |
| The card shows `—` | No device picked for the slot yet, or the device hasn't reported that reading. Check the reading's exact name in Hubitat |
| A reading never arrives | It isn't in the slot's `attributes`, or it is a reading Skypane doesn't pass on |
| `{{…}}` stays as written | It is inside an attribute, or a script added it later. Only text in the original HTML is filled in |
| `data-if` is always shown | It has no operator, so any value counts. Write `dev.switch=on` |
| A button does nothing | The command isn't in the slot's `commands`, no device is picked, a "many" slot has no `data-i`, or the tap and rate rules stopped it: the panel's log then says why (Manager → **Display** → **Logs**). See [section 21](#21-why-the-limits-are-there-and-how-to-ask-for-more) |
| Fast presses go missing | More than the limit in 10 seconds, or a Skypane before 3.1.127 (6 in 10 seconds for every card) |
| Part of your HTML is missing | The cleaning took it out: the install screen lists what. See [section 5](#what-the-cleaning-keeps-in-your-html) |
| A background picture is gone | CSS `url()` only takes `data:image/…` pictures |
| *Card paused: It didn't start (or its code failed)* | Your JavaScript failed while loading. Check for ES6 on an older tablet, or a typo |
| *Card paused: It stopped answering* | A loop that never ends, or very heavy work. Reload the panel after fixing it |
| *Card paused: It tried to load another page* | The card changed its own address. Cards can't do that |
| *This card isn't installed any more* | The card was removed in Manager → Cards while a page still had it |

## 18. Sharing your card

A card is one file, so sharing it is easy: hand out the `.json`. Whoever installs it sees the same install screen,
scan and plain-words list you did.

Before you share it:

- **Raise the version** for every copy you hand out.
- **Scan for personal data:** real names, room or device names, addresses, network addresses.
- **Describe it well:** the `description` is what people read before they install. Say what it shows and which
  devices it needs.
- **Credit what you built on,** and keep its license notice if it needs one.

If you'd like your card considered for this folder, [open an issue](https://github.com/almulder/Skypane/issues) with
the file and a screenshot.

## 19. Checklist

- [ ] `name`, `version`, `author` and a plain `description` are set.
- [ ] `id` is lowercase letters, digits and `-`, and won't change.
- [ ] Template card if you can; script card only when it needs logic.
- [ ] Each slot lists only the readings it reads and the commands it sends.
- [ ] Every setting has a `label` and a sensible `default`.
- [ ] **Check it** passes, and the scan shows nothing you could avoid.
- [ ] The empty cases read well: no device picked, no reading, an unknown value.
- [ ] It looks right small and large, with Icons and Text changed, on a light and a dark theme.
- [ ] Every button works on a real panel.
- [ ] Theme colors with fallbacks; transparent background.
- [ ] ES5 JavaScript if older tablets will show it.
- [ ] No personal data, no addresses, no hidden or encoded code.

## 20. Reference: every limit in one place

| What | Limit |
|---|---|
| Skypane | 3.0.50 or newer for everything here (3.0.49: `many`, `needs`, `max`, `look`, `icon`, setting `tab` and `section`) |
| File in the install box | 300 KB |
| Cards installed | 100 |
| `id` | lowercase letters, digits and `-`, up to 40 |
| `name` / `author` / `description` | 40 / 60 / 300 characters |
| `version` | up to four numbers with dots, optional `-tag` or `+tag` (else `1.0.0`) |
| `tier` | `template` (no `js`) or `script` |
| `size` | `w` 1–12, `h` 1–8 (else 2 × 2) |
| HTML / CSS / JavaScript | 64,000 / 32,000 / 96,000 characters |
| Slots | up to 12; key `[a-zA-Z][a-zA-Z0-9_]{0,23}`; label 40 characters; up to 30 attributes, each `[A-Za-z][A-Za-z0-9_]{0,39}`; commands from the list in section 6 |
| "Many" slot | `max` 1–50 (default 50) |
| Settings | up to 24; key `[a-zA-Z][a-zA-Z0-9_]{0,23}`, unique ignoring capitals; label 40 characters; types `text number bool select color`; text default 60 characters; select 1–20 options of 40 characters; section 40 characters |
| `data-…` attributes | name up to 30 characters, value up to 300 |
| Pictures | `data:image/png`, `jpeg`, `webp`, `gif` (base64) in HTML; also `svg+xml` in CSS `url()` |
| Commands from a card | only declared ones, within 4 s of a touch on the card; in any 10 s at most 50 from a template card, 12 from a script card (6 for both before 3.1.127); not while a PIN pad or pop-up is open |
| Command value | a number, or text up to 64 characters; a button number (`push`) is 1–100 |
| State updates | about 4 a second per card at most (the owner's own changes at once) |
| Watchdog | a check every 5 s; paused after 15 s without starting or answering |

---

## 21. Why the limits are there, and how to ask for more

People install cards made by someone they don't know, on a panel that can switch real things in their home. The limits
keep a card with a mistake in it, or a bad one, from doing harm. They aren't meant to get in the way of a good card.

| Limit | Why |
|---|---|
| A command only within 4 s of a touch | A card can't switch things by itself, at night or while nobody is there |
| 50 commands in 10 s, template card | It has no code, so every command is a press on one of its buttons. 50 is more than quick volume presses need, and still keeps one panel from flooding the hub. The hub itself gets about 5 a second: a very long burst can be refused for a moment |
| 12 commands in 10 s, script card | Skypane sees that the card was touched, but not what your code does with that touch. One touch must not set off a long run of commands |
| Only declared readings and commands | The person installing it sees exactly what the card can read and do |
| Nothing while a PIN pad or pop-up is open | A card can't act behind something the person is busy with |
| No second `on` or `off` to a switch or relay in one of the house's rooms | Some garage doors and gates hang on a relay that moves on every command |
| No network | A card can't send your home's information anywhere |
| Sizes, slots, settings | Older wall tablets have little memory, and a page can hold many cards |
| Stopped after 15 s without an answer | One stuck card must not hold up the panel |

**Making a remote control?** Make it a template card with one `data-cmd` for each button. It gets the higher limit and
needs no code.

### Is a limit in your way?

Please say so. These numbers are choices, and they can change when a real card needs more: the remote control cards
are why a template card went from 6 to 50 presses.
[Open an issue](https://github.com/almulder/Skypane/issues/new) and tell us:

1. **What your card does**, and what you expected to happen.
2. **Which limit you hit**, and what the panel's log says, if it says anything (for example *too many commands
   from one card*; **Keep logs** must be on).
3. **What you need and why**: "a volume button people press 15 times in a row" helps more than "a higher limit".
4. **Your Skypane version**, and the card's `.json` if you can share it. Take out real names, addresses and device
   names first.

Each request gets looked at, and the answer comes in the issue: a changed limit, another way to do it, or the reason it
has to stay. Already found a way around it, like borrowing a command meant for something else? Tell us that too: it
shows us what's missing, and then the card can do it the normal way.
