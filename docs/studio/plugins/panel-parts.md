---
title: "The Astryx kit"
description: "A plugin can draw its panel from the Astryx parts that match the Studio's look, written as a JSON tree."
part: "plugins"
slug: "plugins/panel-parts"
order: 69
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The Astryx kit

A plugin can draw its panel from the Astryx parts that match the Studio's look, written as a JSON tree. The panel then matches the Studio in every theme, light or dark, and brings no code of its own into the Studio's window. This page lists every part and the settings it takes.

A plugin's `panel` drawn as a `ui` is a JSON file holding a tree of Astryx parts, each named by its `astryx` key. The Studio draws each part itself, with only the props this page lists, so the panel looks as good as the Studio in any of its themes, light or dark, and brings no page, stylesheet or code of its own into the Studio's window. A panel drawn this way needs `needs.sockets` 3 or more.

## The file

```json panel
{ "theme": "matcha", "mode": "studio", "ui": [
    { "astryx": "Card", "props": { "padding": 3 }, "children": [
        { "astryx": "Heading", "props": { "level": 3 }, "children": "River" },
        { "astryx": "Slider", "key": "width", "default": 4,
          "props": { "label": "Width", "min": 1, "max": 20 } },
        { "astryx": "Text", "bind": { "children": "said" } },
        { "stage": "river_preview", "height": 320 },
        { "astryx": "Button", "run": "carve_river",
          "props": { "label": "Carve", "variant": "primary" } }
    ] }
] }
```

`theme` and `mode` choose the panel's look (below); both default to `studio`. `ui` is the list of parts, top to bottom. Each item is one of:

- a part, `{ "astryx": "<name>", ... }`;
- words, `{ "text": "..." }`, at most 4000 characters;
- a stage, `{ "stage": "<panel id>", "height": 320 }`: one of the plugin's `stage` panels, from 80 to 1200 pixels high, so a slider sits beside the try-out it changes;
- a board, `{ "board": "<key>", ... }`: the Style editor's canvas for the plugin's own cards (below);
- a drawing, `{ "draw": { ... }, "height": 240 }`: shapes, lines and words given as steps (below);
- a field, `{ "field": { "kind": "vector", ... } }`: one of the Studio's own controls (below);
- a settings view, `{ "settings": "chosen" }`: the Studio's own settings of an object in the scene (below).

A part takes:

- `props`: its props, only those listed for it below;
- `children`: what it holds, when it holds anything: a list of items, or words for a part that holds words;
- `slots`: for a part with slots, each slot's list of items;
- `key` and `default`: for a part the person sets, the key its value is kept under for the game, and where it starts. The values go to the plugin's tools as the panel's values;
- `run` and `args`: for a part that runs a tool, the tool's id and input on top of the panel's values;
- `open`: for a part that opens something when pressed, what it opens (below);
- `search`: for a part that finds rows as the person types, the tool that finds them (below);
- `importer`: for a `FileInput`, the importer the picked file goes to (below);
- `bind`: `{ "<prop>": "<key>" }` fills a prop (or a part's words, as `children`) from a value: one a part keeps, one only shown, which the plugin's tools write with `write_panel`, or a live one, such as `read.count_lamps.total` (below);
- `when`: `{ "key": ..., "is": ... }` or `{ "key": ..., "not": ... }` shows the part only while a value is, or isn't, one thing, and `{ "key": ... }` alone while it is true or not empty;
- `each`: a list, drawn as the part once for each item (below);
- `refresh`: `true` on a button that has the tools in `reads` read again (below);
- `clock`: `{ "of": "<a Clock's key>" }` on a stage or a viewer that moves with a shared clock (below).

A panel holds at most 400 items, nested at most 16 deep.

## Looks

- `theme: studio`: The Studio's own look, as the rest of the Studio is drawn (stone today), so the panel reads as part of it.
- `theme: stone`: Warm stone and slate, earthy and understated, with just enough character to feel handcrafted.
- `theme: neutral`: Restrained warm greys that let what the panel shows lead.
- `theme: butter`: Warm, creamy yellows with a friendly blue accent; its cards also take info, success, warning and error.
- `theme: chocolate`: Warm chocolate browns, rich and cosy.
- `theme: gothic`: Deep blue-greys, dark and dramatic.
- `theme: matcha`: Earthy greens with a calm, organic feel.

- `mode: studio`: The person's own light or dark, as the Studio is drawn.
- `mode: light`: Always light.
- `mode: dark`: Always dark.

### A theme of your own

`theme` can also be a theme of the plugin's own: one of those above to start from, and the few things it changes. It needs `needs.sockets` 26 or more. Pick the base that is nearest, then set only the accent, and look at it before setting more:

```json panel
{ "theme": { "base": "stone",
             "light": { "accent": "#0f766e" },
             "corners": 14,
             "fonts": { "heading": "Fraunces" } },
  "ui": [
    { "astryx": "Heading", "props": { "level": 2 }, "children": "High water at 14:20" },
    { "astryx": "Button", "run": "ring_bell",
      "props": { "label": "Ring the bell", "variant": "primary" } }
] }
```

- `base`: The Astryx theme it starts from, one of the looks above; `studio` when left out.
- `light`: Its colours when the popup is drawn light.
- `dark`: Its colours when the popup is drawn dark.
- `corners`: How round its corners are.
- `fonts`: The faces its headings and its words are in.

`light` and `dark` each take any of these colours, as `#rrggbb` or `oklch(0.52 0.09 185)`:

- `accent`: Main buttons, switches, sliders, links and the page that is open.
- `accent_text`: Words and icons on the accent. Leave it out and the Studio picks white or a dark that reads.
- `surface`: What panels are drawn on. The page behind them and the quieter areas in them follow it.
- `raised`: Cards, menus and popovers, over the surface.
- `text`: Words and icons.
- `muted_text`: Quieter words: hints, captions and units.
- `border`: Lines round panels and fields, and between rows.
- `success`: Something went well.
- `warning`: Something needs a look.
- `danger`: Something went wrong, or a press can't be undone.

What you set is drawn exactly as you set it, or refused with the reason: `plugin check`, the popup and the assistant all give the same answer.

- `text`, `muted_text` and the three statuses need a contrast of 4.5 to 1 on every surface, `accent_text` needs it on the accent, and the accent needs 3 to 1 (WCAG 2.2, AA). `text` and `muted_text` also have to read on coloured cards and secondary buttons, as well as the base's own words do. The answer names the pair, its ratio and a colour that would pass.
- The accent and the three statuses have to look different from each other, so a person never takes a warning for a button.
- A light `surface` stays light and a dark one dark, as the base's badges and charts are made for it.

What you leave out is worked out so that it reads: give only `light` and the dark colours come from it, or the other way round, so the popup still follows the person's Studio. A status you don't set stays the base's own, moved only when a surface of yours would make it harder to read. Over `studio`, which a person may have as Workshop or Stone, what is moved comes from Workshop, so set the accent too when you set a surface.

`corners` is one number, how round a button is in pixels, and the rest follow it. Or give each its own:

- `inner`: 0 to 8, for what sits inside another part, such as a chip in a field.
- `element`: 0 to 16, for buttons, fields and rows.
- `container`: 0 to 24, for panels, cards and menus.
- `page`: 0 to 56, for the largest areas, and matcha's and butter's cards.

`fonts` sets the `heading` face, the `body` face or both, from the open-licence faces the Studio carries:

- `Outfit`: The Studio's own: round, even and modern.
- `Albert Sans`: Plain and quiet, for a tool that is mostly numbers.
- `DM Sans`: Low and friendly, easy to read small.
- `Fraunces`: A soft old-style serif, for headings with character.
- `Fustat`: Broad and calm, with round ends.
- `Playwrite US Trad`: Joined-up handwriting, for a short heading.
- `JetBrains Mono`: Even-width, for a tool about code.

For a face of your own, draw a `screen` panel, which carries its own files. A theme takes no address, `url()`, `var()` or stylesheet.

The theme of the popup's first `ui` panel dresses the whole popup: its sidebar and pages, its boards and cards, its tools' buttons, and every other `ui` panel in the popup that gives no `theme` or `mode`. The bar at the top, with the plugin's name and maker, stays the Studio's own, and so do the plugin's docs and everything the Studio asks. A person can draw any plugin in their own theme instead, from its Help menu or for all of them in Settings under Appearance, so say nothing by colour alone.

Some themes add their own words to a prop:

- `neutral`: a Badge's `variant` also takes `gray`.
- `butter`: a Card's `variant` also takes `info`, `success`, `warning`, `error`.
- `butter`: a ClickableCard's `variant` also takes `info`, `success`, `warning`, `error`.
- `butter`: a SelectableCard's `variant` also takes `info`, `success`, `warning`, `error`.

## The parts

### Calendar

Chooses a day on a calendar.

- Holds: nothing.
- The person sets it: it keeps an ISO date, YYYY-MM-DD, or null under its `key`.

### DateInput

Chooses a calendar day in a field.

- Holds: nothing.
- The person sets it: it keeps an ISO date, YYYY-MM-DD, or null under its `key`.
- `label` (needed): words, at most 140 characters.
- `description`: words, at most 140 characters.
- `hasClear`: `true` or `false`.
- `isDisabled`: `true` or `false`.
- `presentation`: one of `popover`, `bottom-sheet`, `native`, `adaptive-bottom-sheet`, `adaptive-native`.

### DateRangeInput

Chooses the first and last day of a date interval.

- Holds: nothing.
- The person sets it: it keeps an ISO date interval, YYYY-MM-DD/YYYY-MM-DD, or null under its `key`.
- `label` (needed): words, at most 140 characters.
- `description`: words, at most 140 characters.
- `hasClear`: `true` or `false`.
- `isDisabled`: `true` or `false`.

### DateTimeInput

Chooses a local date and time.

- Holds: nothing.
- The person sets it: it keeps an ISO local date and time, YYYY-MM-DDTHH:mm or YYYY-MM-DDTHH:mm:ss, or null under its `key`.
- `label` (needed): words, at most 140 characters.
- `description`: words, at most 140 characters.
- `hasClear`: `true` or `false`.
- `isDisabled`: `true` or `false`.
- `hasSeconds`: `true` or `false`.

### TimeInput

Chooses a local clock time.

- Holds: nothing.
- The person sets it: it keeps an ISO time, HH:mm or HH:mm:ss, or null under its `key`.
- `label` (needed): words, at most 140 characters.
- `description`: words, at most 140 characters.
- `hasClear`: `true` or `false`.
- `isDisabled`: `true` or `false`.
- `hasSeconds`: `true` or `false`.

### Timer

Shows elapsed time from an instant or from when it opens.

- Holds: nothing.
- `start`: an ISO date and time with Z or a numeric offset.
- `format`: one of `elapsed`, `clock`.

### Timestamp

Shows an instant, or the Studio clock when no value is set.

- Holds: nothing.
- `value`: an ISO date and time with Z or a numeric offset.
- `format`: one of `system_date`, `system_time`, `system_date_time`, `relative`.

### CodeBlock

Shows code as read-only text in the Studio's syntax colours.

- Holds: nothing.
- `code` (needed): words, at most 8192 characters.
- `language`: one of `text`, `typescript`, `javascript`, `tsx`, `jsx`, `json`, `html`, `xml`, `svg`, `css`, `scss`, `less`, `python`, `php`, `hack`, `bash`, `shell`, `yaml`, `markdown`.
- `title`: words, at most 140 characters.
- `hasLanguageLabel`: `true` or `false`.
- `hasLineNumbers`: `true` or `false`.
- `isWrapped`: `true` or `false`.

### AlertDialog

A button that asks the person to be sure, inside the plugin's own place, before it runs one of the plugin's tools. The Studio writes the plugin's name on it. A run that needs the person's yes still asks with the Studio's own question.

- Holds: nothing.
- Runs a tool: name it in `run`.
- Needs `needs.sockets` 9 or more.
- `button` (needed): its button: `{ label, icon, variant, size }`.
- `title` (needed): words, at most 120 characters.
- `description`: words, at most 600 characters.
- `actionLabel` (needed): words, at most 60 characters.
- `cancelLabel`: words, at most 60 characters.
- `actionVariant`: one of `primary`, `destructive`.

### AspectRatio

Holds what is inside to a shape, such as 16 by 9.

- Holds: any parts, words and stages.
- `ratio` (needed): a number.
- `shape`: one of `rectangle`, `ellipse`.
- `fit`: one of `cover`, `contain`, `center`.

### Avatar

A person's or thing's initials in a circle. It shows no picture.

- Holds: nothing.
- `name` (needed): words, at most 80 characters.
- `size`: one of `xsm`, `sm`, `md`, `lg`, `xl`.
- `shape`: one of `circle`, `rounded`, `square`.
- `tooltip`: words, at most 200 characters.

### AvatarGroup

Avatars in an overlapping row.

- Holds: Avatar, AvatarGroupOverflow.
- `size`: one of `xsm`, `sm`, `md`, `lg`, `xl`.
- `shape`: one of `circle`, `rounded`, `square`.

### AvatarGroupOverflow

The +N at the end of an avatar group.

- Holds: nothing.
- Goes only inside: AvatarGroup.
- `count` (needed): a whole number from 0 to 9999.

### AvatarStatusDot

A small dot saying how someone is.

- Holds: nothing.
- `variant`: one of `success`, `neutral`, `error`.
- `label`: words, at most 80 characters.

### Badge

A small coloured label.

- Holds: nothing.
- `label` (needed): words, at most 80 characters.
- `variant`: one of `neutral`, `info`, `success`, `warning`, `error`, `blue`, `cyan`, `green`, `orange`, `pink`, `purple`, `red`, `teal`, `yellow`.
- `icon`: an icon's name (below).

### Banner

A message across the panel: information, a warning, an error or a success.

- Holds: any parts, words and stages.
- Slots: `endContent`.
- `status` (needed): one of `info`, `warning`, `error`, `success`.
- `title` (needed): words, at most 200 characters.
- `description`: words, at most 300 characters.
- `icon`: an icon's name (below).
- `container`: one of `card`, `section`.
- `elevation`: one of `none`, `low`, `med`, `high`.
- `collapsible`: `true` or `false`.

### Blockquote

Quoted words.

- Holds: words, `"children": "..."`.
- `cite`: words, at most 200 characters.

### BreadcrumbItem

One step of a breadcrumb trail.

- Holds: words, `"children": "..."`.
- Goes only inside: Breadcrumbs.
- `isCurrent`: `true` or `false`.
- `startIcon`: an icon's name (below).

### Breadcrumbs

Where the person is, as a trail of steps.

- Holds: BreadcrumbItem.
- `label`: words, at most 120 characters.
- `variant`: one of `default`, `supporting`.

### Button

A button that runs one of the plugin's tools.

- Holds: nothing.
- Runs a tool: name it in `run`.
- Opens something when pressed: name it in `open` (below).
- `label` (needed): words, at most 120 characters.
- `variant`: one of `primary`, `secondary`, `ghost`, `destructive`.
- `size`: one of `sm`, `md`, `lg`.
- `elevation`: one of `none`, `low`, `med`, `high`.
- `icon`: an icon's name (below).
- `isIconOnly`: `true` or `false`.
- `isDisabled`: `true` or `false`.
- `isLoading`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `tooltip`: words, at most 200 characters.

### ButtonGroup

Buttons joined in a row or a column.

- Holds: Button, IconButton, ToggleButton, MoreMenu, DropdownMenu.
- `label` (needed): words, at most 120 characters.
- `orientation`: one of `horizontal`, `vertical`.
- `size`: one of `sm`, `md`, `lg`.
- `elevation`: one of `none`, `low`, `med`, `high`.
- `isDisabled`: `true` or `false`.

### Card

A box with an edge and a background.

- Holds: any parts, words and stages.
- `variant`: one of `default`, `transparent`, `muted`, `blue`, `cyan`, `gray`, `green`, `orange`, `pink`, `purple`, `red`, `teal`, `yellow`.
- `elevation`: one of `none`, `low`, `med`, `high`.
- `padding`: a spacing step (below).
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `maxWidth`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `minHeight`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### Carousel

A row that scrolls sideways, one card at a time.

- Holds: any parts, words and stages.
- `label`: words, at most 120 characters.
- `gap`: a spacing step (below).
- `padding`: a spacing step (below).
- `hasButtons`: `true` or `false`.
- `hasEdgeFade`: `true` or `false`.
- `hasLoop`: `true` or `false`.
- `hasSnap`: `true` or `false`.

### Center

Puts what is inside in the middle.

- Holds: any parts, words and stages.
- `axis`: one of `both`, `horizontal`, `vertical`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `maxWidth`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `minHeight`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `padding`: a spacing step (below).
- `isInline`: `true` or `false`.

### Chart

Rows of numbers as lines, areas, bars, shares of a whole, points, a radar, a heat map or a histogram, in the Studio's colours, with each number on hover and as a table.

- Holds: nothing.
- With a `key`, it keeps the `id`s of the rows picked, as a list. Needs `needs.sockets` 32 or more.
- Opens something when pressed: name it in `open` (below). Needs `needs.sockets` 32 or more.
- Needs `needs.sockets` 10 or more.
- `kind` (needed): one of `line`, `area`, `bar`, `share`, `scatter`, `radar`, `heat`, `histogram`.
- `label` (needed): words, at most 120 characters.
- `rows` (needed): up to 5,000 rows: objects of words, numbers and `true` or `false`.
- `x` (needed): words, at most 48 characters.
- `series`: 1 to 8 fields of the rows: `{ field, label, colour }`, `colour` in `#RRGGBB` form.
- `y`: words, at most 48 characters. Needs `needs.sockets` 32 or more.
- `name`: words, at most 48 characters. Needs `needs.sockets` 32 or more.
- `size`: words, at most 48 characters. Needs `needs.sockets` 32 or more.
- `bins`: a whole number from 2 to 60. Needs `needs.sockets` 32 or more.
- `isStacked`: `true` or `false`.
- `unit`: words, at most 12 characters.
- `min`: a number.
- `max`: a number.
- `limit`: a number.
- `limitLabel`: words, at most 60 characters.
- `xLabel`: words, at most 60 characters.
- `yLabel`: words, at most 60 characters.
- `pickedIn`: words, at most 48 characters. Needs `needs.sockets` 32 or more.
- `description`: words, at most 300 characters.
- `height`: a whole number from 80 to 600.

### CheckboxInput

One box to tick.

- Holds: nothing.
- The person sets it: it keeps `true` or `false` under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `isDisabled`: `true` or `false`.
- `size`: one of `sm`, `md`.

### CheckboxList

A list of boxes to tick; it keeps the ticked items' values as a list.

- Holds: CheckboxListItem.
- The person sets it: it keeps the values of the items or options picked, as a list under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `density`: one of `compact`, `balanced`, `spacious`.
- `hasDividers`: `true` or `false`.
- `isDisabled`: `true` or `false`.

### CheckboxListItem

One box of a checkbox list.

- Holds: nothing.
- Goes only inside: CheckboxList.
- Gives its list the value in its `value`.
- `label` (needed): words, at most 120 characters.
- `value` (needed): words, at most 64 characters.
- `description`: words, at most 300 characters.
- `isDisabled`: `true` or `false`.

### Citation

A small numbered mark beside words, naming where they come from; pressing it opens what its `open` names.

- Holds: nothing.
- Opens something when pressed: name it in `open` (below).
- Needs `needs.sockets` 9 or more.
- `number` (needed): a whole number from 1 to 999.
- `title` (needed): words, at most 200 characters.
- `variant`: one of `number`, `label`.
- `icon`: an icon's name (below).

### ClickableCard

A card that runs one of the plugin's tools when pressed.

- Holds: any parts, words and stages.
- Runs a tool: name it in `run`.
- Opens something when pressed: name it in `open` (below). Needs `needs.sockets` 32 or more.
- `label` (needed): words, at most 120 characters.
- `variant`: one of `default`, `transparent`, `muted`, `blue`, `cyan`, `gray`, `green`, `orange`, `pink`, `purple`, `red`, `teal`, `yellow`.
- `elevation`: one of `none`, `low`, `med`, `high`.
- `padding`: a spacing step (below).
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `isDisabled`: `true` or `false`.

### Clock

Play, a bar to drag, repeat and a speed, for the viewers that read it with `clock` (below): it moves them together. It keeps the second it last stood still at.

- Holds: nothing.
- The person sets it: it keeps a number, held to its `min` and `max` under its `key`.
- Needs `needs.sockets` 32 or more.
- `label` (needed): words, at most 120 characters.
- `seconds` (needed): a number.
- `loop`: `true` or `false`.
- `fps`: a number.
- `marks`: marks: `{ value, label }`.

### Code

Words in the code typeface, inside a line.

- Holds: words, `"children": "..."`.
- `color`: one of `primary`, `secondary`, `inherit`.

### Collapsible

Parts under a heading that folds away.

- Holds: any parts, words and stages.
- `trigger` (needed): words, at most 120 characters.
- `defaultIsOpen`: `true` or `false`.
- `isDisabled`: `true` or `false`.
- `chevronPosition`: one of `start`, `end`.
- `kind`: one of `Stage`, `Controls`, `Table`, `Tree`, `Timeline`, `Curve`, `Canvas`, `Log`.
- `note`: words, at most 120 characters.

### CollapsibleGroup

Collapsibles together, one or several open at a time.

- Holds: Collapsible.
- `type`: one of `single`, `multiple`.
- `hasDividers`: `true` or `false`.
- `density`: one of `compact`, `balanced`, `spacious`.
- `chevronPosition`: one of `start`, `end`.

### Colour

The Studio colour picker, a hex field and optional named swatches.

- Holds: nothing.
- The person sets it: it keeps an opaque colour in `#RRGGBB` form under its `key`.
- `label` (needed): words, at most 120 characters.
- `isDisabled`: `true` or `false`.
- `swatches`: up to 16 swatches: `{ label, hex }`.

### Compare

Two to four rows side by side, which the person chooses: their models at one scale and turned together, their pictures, and the fields listed, with what differs marked.

- Holds: nothing.
- With a `key`, it keeps the `id`s of the rows picked, as a list.
- Opens something when pressed: name it in `open` (below).
- Needs `needs.sockets` 32 or more.
- `label` (needed): words, at most 120 characters.
- `rows` (needed): up to 5,000 rows: objects of words, numbers and `true` or `false`.
- `fields` (needed): 1 to 24 fields of the rows: `{ field, label, unit, better }`, `better` one of `more` and `less`.
- `model`: words, at most 48 characters.
- `picture`: words, at most 48 characters.
- `pickedIn`: words, at most 48 characters.
- `height`: a whole number from 80 to 1200.

### ComplexSelector

A button showing what is picked; it opens a list the person searches by typing, each row with its icon and detail. Give its rows as `options`, or name the tool that finds them in `search`.

- Holds: nothing.
- The person sets it: it keeps the row picked, or `null`: the option's value, or `{ value, label }` when a tool finds the rows under its `key`.
- Needs `needs.sockets` 9 or more.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `options`: options: words, or `{ value, label, description, icon }`.
- `placeholder`: words, at most 120 characters.
- `emptySearchText`: words, at most 120 characters.
- `hasEntriesOnFocus`: `true` or `false`.
- `maxMenuItems`: a whole number from 1 to 64.
- `hasClear`: `true` or `false`.
- `size`: one of `sm`, `md`, `lg`.
- `isDisabled`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### ContextMenu

An area with a menu of its own, opened by a right-click or the keyboard's menu key; each item runs one of the plugin's tools.

- Holds: any parts, words and stages.
- Needs `needs.sockets` 9 or more.
- `items` (needed): items: `{ label, icon, description, run, args, destructive }` or `{ "divider": true }`; an item with `run` runs that tool.
- `label`: words, at most 120 characters.
- `isDisabled`: `true` or `false`.

### Dialog

A button that opens a card over the plugin's own place, holding any parts. The Studio writes the plugin's name on it, and it never covers the popup's head, the chat or another window. A button in its `footer` closes it when pressed.

- Holds: any parts, words and stages.
- Slots: `footer`.
- Needs `needs.sockets` 9 or more.
- `button` (needed): its button: `{ label, icon, variant, size }`.
- `title` (needed): words, at most 120 characters.
- `description`: words, at most 300 characters.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### Divider

A line between parts, with words on it if given.

- Holds: nothing.
- `orientation`: one of `horizontal`, `vertical`.
- `label`: words, at most 80 characters.
- `variant`: one of `subtle`, `strong`.
- `isFullBleed`: `true` or `false`.

### DropdownMenu

A button that opens a menu; each item runs one of the plugin's tools.

- Holds: nothing.
- `items` (needed): items: `{ label, icon, description, run, args, destructive }` or `{ "divider": true }`; an item with `run` runs that tool.
- `button` (needed): its button: `{ label, icon, variant, size }`.
- `hasChevron`: `true` or `false`.

### EmptyState

What a panel shows when it has nothing yet.

- Holds: nothing.
- Slots: `actions`.
- `title` (needed): words, at most 200 characters.
- `description`: words, at most 300 characters.
- `icon`: an icon's name (below).
- `headingLevel`: a whole number from 1 to 6.
- `isCompact`: `true` or `false`.

### FileInput

A field that opens the Studio's own file picker and hands the one file picked to the plugin's `importer` it names. It offers the kinds of file the importer's `accepts` lists, and the plugin never sees where the file is.

- Holds: nothing.
- Needs `needs.sockets` 9 or more.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `placeholder`: words, at most 120 characters.
- `isDisabled`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### FormLayout

Lays inputs out as a form.

- Holds: any parts, words and stages.
- `direction`: one of `vertical`, `horizontal`, `horizontal-labels`.

### Gauge

One number against its range, with where it stops being fine.

- Holds: nothing.
- Needs `needs.sockets` 10 or more.
- `label` (needed): words, at most 120 characters.
- `value` (needed): a number.
- `min`: a number.
- `max`: a number.
- `unit`: words, at most 12 characters.
- `warnFrom`: a number.
- `badFrom`: a number.
- `warnLabel`: words, at most 40 characters.
- `badLabel`: words, at most 40 characters.
- `description`: words, at most 300 characters.

### Grid

Parts in columns.

- Holds: any parts, words and stages.
- `columns`: a whole number, or `{ minWidth, max }`.
- `gap`: a spacing step (below).
- `rowGap`: a spacing step (below).
- `columnGap`: a spacing step (below).
- `rowHeight`: a whole number from 1 to 2000.
- `align`: one of `start`, `center`, `end`, `stretch`.
- `justify`: one of `start`, `center`, `end`, `stretch`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### GridSpan

One part of a grid that spans more than one column or row.

- Holds: any parts, words and stages.
- `columns`: a whole number from 1 to 12.
- `rows`: a whole number from 1 to 12.

### HStack

Parts in a row.

- Holds: any parts, words and stages.
- `gap`: a spacing step (below).
- `padding`: a spacing step (below).
- `hAlign`: one of `start`, `center`, `end`, `stretch`, `between`, `around`, `evenly`.
- `vAlign`: one of `start`, `center`, `end`, `stretch`, `between`, `around`, `evenly`.
- `wrap`: one of `nowrap`, `wrap`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### Heading

A heading.

- Holds: words, `"children": "..."`.
- `level` (needed): a whole number from 1 to 6.
- `type`: one of `display-1`, `display-2`, `display-3`.
- `weight`: one of `normal`, `medium`, `semibold`, `bold`.
- `color`: one of `primary`, `secondary`, `disabled`, `placeholder`, `accent`, `inherit`.
- `maxLines`: a whole number from 1 to 20.
- `justify`: one of `start`, `center`, `end`.

### HoverCard

Parts with a small card of more about them, shown while the pointer or the keyboard is on them. The card is only to read: nothing on it runs, opens or keeps anything.

- Holds: any parts, words and stages.
- Slots: `content`.
- Needs `needs.sockets` 9 or more.
- `placement`: one of `above`, `below`, `start`, `end`.
- `alignment`: one of `start`, `center`, `end`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### Icon

One of the Studio's icons.

- Holds: nothing.
- `icon` (needed): an icon's name (below).
- `color`: one of `primary`, `secondary`, `tertiary`, `disabled`, `accent`, `success`, `error`, `warning`, `inherit`, `blue`, `red`, `green`, `gray`, `cyan`, `teal`, `yellow`, `orange`, `pink`, `purple`.
- `size`: one of `xsm`, `sm`, `md`, `lg`.
- `label`: words, at most 80 characters.

### IconButton

A button showing only an icon; it runs one of the plugin's tools.

- Holds: nothing.
- Runs a tool: name it in `run`.
- Opens something when pressed: name it in `open` (below).
- `icon` (needed): an icon's name (below).
- `label` (needed): words, at most 120 characters.
- `variant`: one of `primary`, `secondary`, `ghost`, `destructive`.
- `size`: one of `sm`, `md`, `lg`.
- `isDisabled`: `true` or `false`.
- `tooltip`: words, at most 200 characters.

### InputGroup

Inputs and words joined in one row.

- Holds: TextInput, NumberInput, Selector, InputGroupText, Button, IconButton.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `isDisabled`: `true` or `false`.
- `size`: one of `sm`, `md`, `lg`.

### InputGroupText

Words joined to an input, such as a unit.

- Holds: words, `"children": "..."`.
- Goes only inside: InputGroup.

### Item

A row with a label, words under it and parts at either end; it runs a tool when pressed, if given one.

- Holds: nothing.
- Slots: `startContent`, `endContent`.
- Runs a tool: name it in `run`.
- Opens something when pressed: name it in `open` (below). Needs `needs.sockets` 32 or more.
- `label` (needed): words, at most 200 characters.
- `description`: words, at most 300 characters.
- `density`: one of `compact`, `balanced`, `spacious`.
- `align`: one of `center`, `start`.
- `isSelected`: `true` or `false`.
- `isDisabled`: `true` or `false`.

### Kbd

A key or keys to press, such as `mod+S`.

- Holds: nothing.
- `keys` (needed): words, at most 40 characters.

### Lightbox

Pictures the person looks at big, one at a time, over the plugin's own place: from the plugin's folder, or the game's own assets. With a `button` it opens from that; without one it shows its pictures small, and pressing one opens it.

- Holds: nothing.
- Needs `needs.sockets` 9 or more.
- `media` (needed): at most 24 pictures: `{ picture | asset, alt, caption }`.
- `button`: its button: `{ label, icon, variant, size }`.
- `label`: words, at most 120 characters.
- `hasZoom`: `true` or `false`.

### Link

Words that open what their `open` names when pressed: one of the popup's pages, an asset, a scene object or a file in the Studio, or a web site the plugin's `reaches.sites` lists. The Studio shows the person a web address in full and opens it only when they say yes.

- Holds: words, `"children": "..."`.
- Opens something when pressed: name it in `open` (below).
- Needs `needs.sockets` 9 or more.
- `type`: one of `body`, `large`, `label`, `supporting`, `code`, `display-1`, `display-2`, `display-3`, `inherit`.
- `size`: one of `4xs`, `3xs`, `2xs`, `xsm`, `sm`, `base`, `lg`, `xl`, `2xl`, `3xl`, `4xl`.
- `weight`: one of `normal`, `medium`, `semibold`, `bold`.
- `color`: one of `primary`, `secondary`, `disabled`, `placeholder`, `accent`, `inherit`.
- `hasUnderline`: `true` or `false`.
- `isStandalone`: `true` or `false`.
- `tooltip`: words, at most 200 characters.
- `isDisabled`: `true` or `false`.

### List

A list of rows.

- Holds: ListItem.
- Slots: `header`.
- `density`: one of `compact`, `balanced`, `spacious`.
- `hasDividers`: `true` or `false`.
- `listStyle`: one of `none`, `disc`, `decimal`, `circle`.

### ListItem

One row of a list; it runs a tool when pressed, if given one.

- Holds: nothing.
- Goes only inside: List.
- Slots: `startContent`, `endContent`.
- Runs a tool: name it in `run`.
- Opens something when pressed: name it in `open` (below). Needs `needs.sockets` 32 or more.
- `label` (needed): words, at most 200 characters.
- `description`: words, at most 300 characters.
- `isDisabled`: `true` or `false`.
- `isSelected`: `true` or `false`.

### Markdown

Words written in Markdown. Links show as words and pictures are left out; fenced code shows without colours.

- Holds: words, `"children": "..."`.
- `density`: one of `default`, `compact`.
- `headingLevelStart`: a whole number from 1 to 6.

### MetadataList

Labels and their values, in columns.

- Holds: MetadataListItem.
- `columns`: one of `multi`, `single`.
- `label`: words, at most 120 characters.
- `orientation`: one of `horizontal`, `vertical`.
- `title`: words, at most 120 characters.
- `maxNumOfItems`: a whole number from 1 to 100.

### MetadataListItem

One label and its value.

- Holds: any parts, words and stages.
- Goes only inside: MetadataList.
- `label` (needed): words, at most 120 characters.
- `icon`: an icon's name (below).

### MoreMenu

A ... button that opens a menu; each item runs one of the plugin's tools.

- Holds: nothing.
- `items` (needed): items: `{ label, icon, description, run, args, destructive }` or `{ "divider": true }`; an item with `run` runs that tool.
- `label`: words, at most 120 characters.
- `variant`: one of `primary`, `secondary`, `ghost`, `destructive`.
- `size`: one of `sm`, `md`, `lg`.
- `icon`: an icon's name (below).
- `isDisabled`: `true` or `false`.

### MultiSelector

A drop-down list to pick several from; it keeps their values as a list.

- Holds: nothing.
- The person sets it: it keeps the values of the items or options picked, as a list under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `options` (needed): options: words, or `{ value, label, description, icon }`.
- `placeholder`: words, at most 120 characters.
- `size`: one of `sm`, `md`, `lg`.
- `variant`: one of `input`, `secondary`, `ghost`.
- `hasSelectAll`: `true` or `false`.
- `hasSearch`: `true` or `false`.
- `maxBadges`: a whole number from 0 to 64.
- `isDisabled`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### NumberInput

A number in a box. With a `placeholder` and no `default` it starts empty, and a press leaves it out for the tool to choose.

- Holds: nothing.
- The person sets it: it keeps a number, held to its `min` and `max` under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `min`: a number.
- `max`: a number.
- `step`: a number.
- `units`: words, at most 20 characters.
- `isIntegerOnly`: `true` or `false`.
- `hasNumberSteppers`: `true` or `false`.
- `placeholder`: words, at most 120 characters.
- `size`: one of `sm`, `md`, `lg`.
- `isDisabled`: `true` or `false`.
- `isReadOnly`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### Pagination

Page numbers; it keeps the page, from 1. It shows numbers, never one dot a page, so a long list stays tidy.

- Holds: nothing.
- The person sets it: it keeps a page number from 1 under its `key`.
- `totalItems`: a whole number from 0 to 1000000.
- `totalPages`: a whole number from 1 to 100000.
- `pageSize`: a whole number from 1 to 1000.
- `variant`: one of `pages`, `count`, `compact`, `input`, `none`.
- `hasFirstLast`: `true` or `false`.
- `size`: one of `sm`, `md`.
- `isDisabled`: `true` or `false`.
- `label`: words, at most 120 characters.

### Picture

A picture as wide as the panel, whole and in its own shape: one from the plugin's folder (`picture`) or one of the game's assets by its id (`asset`), never an address. `alt` says what it shows. Give `height` with `fit` to crop it to a box. With `open`, pressing it opens what that names.

- Holds: nothing.
- Opens something when pressed: name it in `open` (below).
- Needs `needs.sockets` 19 or more.
- `picture`: a picture in the plugin's folder by its place there, such as `pictures/fox.png` (.png, .jpg, .jpeg, .webp).
- `asset`: one of the game's assets, by its id.
- `alt` (needed): words, at most 200 characters.
- `caption`: words, at most 300 characters.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `fit`: one of `contain`, `cover`.

### PictureView

A picture the person looks into: zoom, move, one channel, what is behind it, three by three to check its edges, its frames, and a second picture wiped against it. The pixel under the pointer is said in words.

- Holds: nothing.
- Needs `needs.sockets` 32 or more.
- `label` (needed): words, at most 120 characters.
- `picture`: a picture in the plugin's folder by its place there, such as `pictures/fox.png` (.png, .jpg, .jpeg, .webp).
- `asset`: one of the game's assets, by its id.
- `beside`: one of the game's assets, by its id.
- `besideLabel`: words, at most 60 characters.
- `height`: a whole number from 80 to 1200.
- `bar`: one of `full`, `small`, `none`.
- `channel`: one of `all`, `red`, `green`, `blue`, `alpha`.
- `background`: one of `checks`, `dark`, `light`.
- `isTiled`: `true` or `false`.
- `isPixelated`: `true` or `false`.
- `columns`: a whole number from 1 to 64.
- `rows`: a whole number from 1 to 64.
- `frames`: a whole number from 1 to 4096.
- `fps`: a whole number from 1 to 60.

### Popover

A button that opens a small card beside it, holding any parts, inside the plugin's own place.

- Holds: any parts, words and stages.
- Needs `needs.sockets` 9 or more.
- `button` (needed): its button: `{ label, icon, variant, size }`.
- `placement`: one of `above`, `below`, `start`, `end`.
- `alignment`: one of `start`, `center`, `end`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `label`: words, at most 120 characters.

### PowerSearch

A search box that builds filters from the `fields` the file declares; it keeps the filters set as a list. Its tools get them with the panel's values and do the finding.

- Holds: nothing.
- The person sets it: it keeps the filters set, as a list of `{ field, op, value }` under its `key`.
- Needs `needs.sockets` 9 or more.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `fields` (needed): 1 to 16 fields: `{ key, label, is, options, min, max, icon }` (below).
- `placeholder`: words, at most 120 characters.
- `hasClear`: `true` or `false`.
- `resultCount`: a number.
- `size`: one of `sm`, `md`, `lg`.
- `isDisabled`: `true` or `false`.

### ProgressBar

How far along something is; `value` can be bound to a value a tool writes.

- Holds: nothing.
- `value`: a number.
- `max`: a number.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `hasValueLabel`: `true` or `false`.
- `variant`: one of `accent`, `success`, `warning`, `neutral`, `error`.
- `isIndeterminate`: `true` or `false`.
- `isDisabled`: `true` or `false`.

### RadioList

Round buttons to pick one from; it keeps the picked item's value.

- Holds: RadioListItem.
- The person sets it: it keeps the value of the one item or option picked under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `orientation`: one of `horizontal`, `vertical`.
- `isDisabled`: `true` or `false`.
- `size`: one of `sm`, `md`.

### RadioListItem

One round button of a radio list.

- Holds: nothing.
- Goes only inside: RadioList.
- Gives its list the value in its `value`.
- `label` (needed): words, at most 120 characters.
- `value` (needed): words, at most 64 characters.
- `description`: words, at most 300 characters.
- `isDisabled`: `true` or `false`.

### ScrollableArea

An area that scrolls when what is inside is taller or wider.

- Holds: any parts, words and stages.
- `label` (needed): words, at most 120 characters.
- `axis`: one of `inline`, `block`, `both`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `maxWidth`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `minHeight`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `padding`: a spacing step (below).

### Section

A part of the panel with its own background.

- Holds: any parts, words and stages.
- `variant`: one of `section`, `transparent`, `muted`.
- `padding`: a spacing step (below).
- `dividers`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `title`: words, at most 120 characters.
- `kind`: one of `Stage`, `Controls`, `Table`, `Tree`, `Timeline`, `Curve`, `Canvas`, `Log`.
- `note`: words, at most 120 characters.

### SegmentedControl

Joined buttons to pick one from; it keeps the picked item's value.

- Holds: SegmentedControlItem.
- The person sets it: it keeps the value of the one item or option picked under its `key`.
- `label` (needed): words, at most 120 characters.
- `size`: one of `sm`, `md`, `lg`.
- `layout`: one of `hug`, `fill`.
- `isDisabled`: `true` or `false`.

### SegmentedControlItem

One button of a segmented control.

- Holds: nothing.
- Goes only inside: SegmentedControl.
- Gives its list the value in its `value`.
- `value` (needed): words, at most 64 characters.
- `label` (needed): words, at most 80 characters.
- `isLabelHidden`: `true` or `false`.
- `icon`: an icon's name (below).
- `isDisabled`: `true` or `false`.

### SelectableCard

A card the person picks or unpicks.

- Holds: any parts, words and stages.
- The person sets it: it keeps `true` or `false` under its `key`.
- `label` (needed): words, at most 120 characters.
- `variant`: one of `default`, `transparent`, `muted`, `blue`, `cyan`, `gray`, `green`, `orange`, `pink`, `purple`, `red`, `teal`, `yellow`.
- `elevation`: one of `none`, `low`, `med`, `high`.
- `padding`: a spacing step (below).
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `isDisabled`: `true` or `false`.

### Selector

A drop-down list to pick one from; it keeps the picked option's value.

- Holds: nothing.
- The person sets it: it keeps the value of the one item or option picked under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `options` (needed): options: words, or `{ value, label, description, icon }`.
- `placeholder`: words, at most 120 characters.
- `size`: one of `sm`, `md`, `lg`.
- `variant`: one of `input`, `secondary`, `ghost`.
- `hasSearch`: `true` or `false`.
- `isDisabled`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### Skeleton

A grey shape where something is loading.

- Holds: nothing.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `index`: a whole number from 0 to 100.

### Slider

A number on a slider.

- Holds: nothing.
- The person sets it: it keeps a number, held to its `min` and `max` under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `min`: a number.
- `max`: a number.
- `step`: a number.
- `orientation`: one of `horizontal`, `vertical`.
- `valueDisplay`: one of `tooltip`, `text`, `none`.
- `marks`: marks: `{ value, label }`.
- `isDisabled`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### SoundView

A sound as its wave: play, a bar to drag, repeat and marks. With a `key` the person drags over a part of it.

- Holds: nothing.
- With a `key`, it keeps the part chosen, `{ from, to }` in seconds, or `null`.
- Needs `needs.sockets` 32 or more.
- `label` (needed): words, at most 120 characters.
- `asset` (needed): one of the game's assets, by its id.
- `height`: a whole number from 48 to 400.
- `bar`: one of `full`, `small`, `none`.
- `loop`: `true` or `false`.
- `marks`: marks: `{ value, label }`.
- `starts`: a number.

### Spinner

A turning circle while something works.

- Holds: nothing.
- `size`: one of `sm`, `md`, `lg`, `xl`.
- `shade`: one of `default`, `onMedia`, `subtle`, `inherit`.
- `label`: words, at most 80 characters.

### Stack

Parts in a row or a column.

- Holds: any parts, words and stages.
- `direction`: one of `horizontal`, `vertical`.
- `gap`: a spacing step (below).
- `padding`: a spacing step (below).
- `hAlign`: one of `start`, `center`, `end`, `stretch`, `between`, `around`, `evenly`.
- `vAlign`: one of `start`, `center`, `end`, `stretch`, `between`, `around`, `evenly`.
- `wrap`: one of `nowrap`, `wrap`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `isScrollable`: `true` or `false`.

### StackItem

One part of a stack that grows or keeps its size.

- Holds: any parts, words and stages.
- `size`: one of `fill`, `hug`.
- `isScrollable`: `true` or `false`.

### StatusDot

A coloured dot saying how something is.

- Holds: nothing.
- `variant` (needed): one of `success`, `warning`, `error`, `accent`, `neutral`.
- `label` (needed): words, at most 80 characters.
- `isPulsing`: `true` or `false`.
- `tooltip`: words, at most 200 characters.

### Step

One step of a stepper.

- Holds: any parts, words and stages.
- Goes only inside: Stepper.
- `step` (needed): a whole number from 0 to 100.
- `label` (needed): words, at most 120 characters.
- `description`: words, at most 300 characters.
- `status`: one of `accent`, `success`, `warning`, `error`.
- `isDisabled`: `true` or `false`.
- `isOptional`: `true` or `false`.

### Stepper

Numbered steps, one of them the step now; `activeStep` can be bound to a value a tool writes.

- Holds: Step.
- `activeStep` (needed): a whole number from 0 to 100.
- `orientation`: one of `horizontal`, `vertical`.
- `label`: words, at most 120 characters.
- `density`: one of `compact`, `balanced`, `spacious`.

### Switch

On or off.

- Holds: nothing.
- The person sets it: it keeps `true` or `false` under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `isDisabled`: `true` or `false`.
- `size`: one of `sm`, `md`.
- `labelPosition`: one of `start`, `end`.
- `labelSpacing`: one of `hug`, `spread`.

### Tab

One tab of a tab list.

- Holds: nothing.
- Goes only inside: TabList.
- Gives its list the value in its `value`.
- `value` (needed): words, at most 64 characters.
- `label` (needed): words, at most 80 characters.
- `isLabelHidden`: `true` or `false`.
- `icon`: an icon's name (below).

### TabList

Tabs to pick one from; it keeps the picked tab's value, which parts' `when` can show by.

- Holds: Tab.
- The person sets it: it keeps the value of the one item or option picked under its `key`.
- `size`: one of `sm`, `md`, `lg`.
- `layout`: one of `hug`, `fill`.
- `hasDivider`: `true` or `false`.
- `isFullBleed`: `true` or `false`.

### Table

Rows under column headings; `data` can be bound to rows a tool writes, or to the plugin's own data assets.

- Holds: nothing.
- With a `key`, it keeps the `id`s of the rows picked, as a list. Needs `needs.sockets` 32 or more.
- Opens something when pressed: name it in `open` (below). Needs `needs.sockets` 32 or more.
- `columns` (needed): columns: `{ key, header, align, width, kind, unit, toneKey, tones, pictureKey, assetKey, edit, buttons }`.
- `data`: up to 5,000 rows: objects of words, numbers and `true` or `false`.
- `edits`: words, at most 64 characters. Needs `needs.sockets` 32 or more.
- `isSortable`: `true` or `false`. Needs `needs.sockets` 32 or more.
- `sort`: the order it starts in: `{ key, isDescending }`. Needs `needs.sockets` 32 or more.
- `hasSearch`: `true` or `false`. Needs `needs.sockets` 32 or more.
- `density`: one of `compact`, `balanced`, `spacious`.
- `dividers`: one of `rows`, `columns`, `grid`, `none`.
- `isStriped`: `true` or `false`.
- `hasHover`: `true` or `false`.
- `verticalAlign`: one of `middle`, `top`, `bottom`.
- `textOverflow`: one of `wrap`, `truncate`.

### Text

Words.

- Holds: words, `"children": "..."`.
- `type`: one of `body`, `large`, `label`, `supporting`, `code`, `display-1`, `display-2`, `display-3`, `inherit`.
- `size`: one of `4xs`, `3xs`, `2xs`, `xsm`, `sm`, `base`, `lg`, `xl`, `2xl`, `3xl`, `4xl`.
- `color`: one of `primary`, `secondary`, `disabled`, `placeholder`, `accent`, `inherit`.
- `weight`: one of `normal`, `medium`, `semibold`, `bold`.
- `display`: one of `inline`, `block`.
- `maxLines`: a whole number from 1 to 50.
- `justify`: one of `start`, `center`, `end`.
- `textWrap`: one of `wrap`, `nowrap`, `balance`, `pretty`.
- `hasStrikethrough`: `true` or `false`.
- `hasTabularNumbers`: `true` or `false`.

### TextArea

Lines of words in a box.

- Holds: nothing.
- The person sets it: it keeps words under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `placeholder`: words, at most 120 characters.
- `rows`: a whole number from 1 to 30.
- `maxLength`: a whole number from 1 to 4000.
- `size`: one of `sm`, `md`, `lg`.
- `isDisabled`: `true` or `false`.
- `isReadOnly`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### TextInput

Words in a box.

- Holds: nothing.
- The person sets it: it keeps words under its `key`.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `placeholder`: words, at most 120 characters.
- `size`: one of `sm`, `md`, `lg`.
- `isDisabled`: `true` or `false`.
- `isReadOnly`: `true` or `false`.
- `hasClear`: `true` or `false`.
- `startIcon`: an icon's name (below).
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### Thumbnail

A small picture: one from the plugin's folder (`picture`) or one of the game's assets by its id (`asset`), never an address. With `open`, pressing it opens what that names. Its `size` is 28 points a side at `xsm`, 40 at `sm`, 56 at `md` and 96 at `lg`, as it is when left out: `xsm` and `sm` suit a list's rows and a heading.

- Holds: nothing.
- Opens something when pressed: name it in `open` (below).
- Needs `needs.sockets` 9 or more.
- `picture`: a picture in the plugin's folder by its place there, such as `pictures/fox.png` (.png, .jpg, .jpeg, .webp).
- `asset`: one of the game's assets, by its id.
- `label`: words, at most 120 characters.
- `alt`: words, at most 200 characters.
- `size`: one of `xsm`, `sm`, `md`, `lg`. Needs `needs.sockets` 27 or more.
- `isDisabled`: `true` or `false`.

### Toast

A line in the Studio's own notice, with the plugin's name, each time a tool writes new words to the key its `body` is bound to. It draws nothing in the panel.

- Holds: nothing.
- Needs `needs.sockets` 9 or more.
- `body` (needed): words, at most 200 characters.
- `type`: one of `info`, `error`.

### ToggleButton

A button that stays pressed or not. In a toggle button group it names the `value` it gives the group, and the group keeps it.

- Holds: nothing.
- The person sets it: it keeps `true` or `false` under its `key`.
- `label` (needed): words, at most 120 characters.
- `size`: one of `sm`, `md`, `lg`.
- `elevation`: one of `none`, `low`, `med`, `high`.
- `icon`: an icon's name (below).
- `pressedIcon`: an icon's name (below).
- `isIconOnly`: `true` or `false`.
- `isDisabled`: `true` or `false`.
- `tooltip`: words, at most 200 characters.
- `value`: words, at most 64 characters.

### ToggleButtonGroup

Toggle buttons to pick one from (`type` single, the value of the picked one) or several (`type` multiple, a list). Each button names its `value`.

- Holds: ToggleButton.
- The person sets it: it keeps one value, or a list when its `type` is `multiple` under its `key`.
- `label` (needed): words, at most 120 characters.
- `type`: one of `single`, `multiple`.
- `orientation`: one of `horizontal`, `vertical`.
- `size`: one of `sm`, `md`, `lg`.
- `isDisabled`: `true` or `false`.

### Token

A small chip with a label; it runs a tool when pressed, if given one.

- Holds: nothing.
- Runs a tool: name it in `run`.
- `label` (needed): words, at most 80 characters.
- `size`: one of `sm`, `md`, `lg`.
- `color`: one of `default`, `red`, `orange`, `yellow`, `green`, `teal`, `cyan`, `blue`, `purple`, `pink`, `gray`.
- `icon`: an icon's name (below).
- `isDisabled`: `true` or `false`.
- `description`: words, at most 200 characters.

### Tokenizer

Picks several rows by typing to find each; it keeps them as a list. Give its rows as `options`, or name the tool that finds them in `search`.

- Holds: nothing.
- The person sets it: it keeps the rows picked, as a list: the options' values, or `{ value, label }` each when a tool finds the rows under its `key`.
- Needs `needs.sockets` 9 or more.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `options`: options: words, or `{ value, label, description, icon }`.
- `placeholder`: words, at most 120 characters.
- `emptySearchText`: words, at most 120 characters.
- `hasEntriesOnFocus`: `true` or `false`.
- `maxMenuItems`: a whole number from 1 to 64.
- `maxEntries`: a whole number from 1 to 64.
- `hasClear`: `true` or `false`.
- `size`: one of `sm`, `md`, `lg`.
- `isDisabled`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### Toolbar

A bar of parts: at its start, its middle and its end.

- Holds: nothing.
- Slots: `startContent`, `centerContent`, `endContent`.
- `label` (needed): words, at most 120 characters.
- `size`: one of `sm`, `md`, `lg`.
- `gap`: a spacing step (below).
- `orientation`: one of `horizontal`, `vertical`.
- `variant`: one of `section`, `transparent`, `muted`.
- `dividers`: `true` or `false`.

### Tooltip

Words that show while the pointer is over what is inside.

- Holds: any parts, words and stages.
- `content` (needed): words, at most 300 characters.
- `placement`: one of `above`, `below`, `start`, `end`.

### TreeList

A tree of rows that fold. Give the tree a key to keep a selected row.

- Holds: nothing.
- With a `key`, the tree keeps the selected item's id or `null`. An optional `default` names the first selected item.
- `items` (needed): items: `{ id, label, description, icon, badge, children }`.
- `density`: one of `compact`, `balanced`, `spacious`.
- `variant`: one of `lineGuides`, `noGuides`.

### Typeahead

Picks one row by typing to find it. Give its rows as `options`, or name the tool that finds them in `search`.

- Holds: nothing.
- The person sets it: it keeps the row picked, or `null`: the option's value, or `{ value, label }` when a tool finds the rows under its `key`.
- Needs `needs.sockets` 9 or more.
- `label` (needed): words, at most 120 characters.
- `isLabelHidden`: `true` or `false`.
- `description`: words, at most 300 characters.
- `options`: options: words, or `{ value, label, description, icon }`.
- `placeholder`: words, at most 120 characters.
- `emptySearchText`: words, at most 120 characters.
- `hasEntriesOnFocus`: `true` or `false`.
- `maxMenuItems`: a whole number from 1 to 64.
- `hasClear`: `true` or `false`.
- `size`: one of `sm`, `md`, `lg`.
- `isDisabled`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### VStack

Parts in a column.

- Holds: any parts, words and stages.
- `gap`: a spacing step (below).
- `padding`: a spacing step (below).
- `hAlign`: one of `start`, `center`, `end`, `stretch`, `between`, `around`, `evenly`.
- `vAlign`: one of `start`, `center`, `end`, `stretch`, `between`, `around`, `evenly`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.

### Video

A short silent video from the plugin's folder, never an address, playing while it is in sight. `poster` is the still picture shown until it plays, when the computer asks for less motion and when it can't play; `alt` says what it shows. With `loop` it starts again at its end. The person can pause it.

- Holds: nothing.
- Needs `needs.sockets` 19 or more.
- `video` (needed): a short silent video in the plugin's folder by its place there, such as `videos/carve.mp4` (.mp4, .webm).
- `poster` (needed): a picture in the plugin's folder by its place there, such as `pictures/fox.png` (.png, .jpg, .jpeg, .webp).
- `alt` (needed): words, at most 200 characters.
- `caption`: words, at most 300 characters.
- `loop`: `true` or `false`.
- `width`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `height`: a size: pixels as a number, or a number with `px`, `%` or `rem`.
- `fit`: one of `contain`, `cover`.

### VisuallyHidden

Words a screen reader reads that don't show.

- Holds: words, `"children": "..."`.

Date controls and CodeBlock come styled. The pickers keep ISO text or `null` when cleared. Timer and Timestamp take an ISO instant written by a tool, and use the Studio's clock when it is absent. CodeBlock shows plain text when `language` is omitted or `text`.

## The Studio's own fields

Set `needs.sockets` to 10 or later for this section.

A field is one control of the kind a `controls` panel lists (SOCKETS.md has every kind), put anywhere a part goes. It has the kinds Astryx has no part for: `vector`, `range`, `curve`, `gradient`, `flags`, `dial`, `pad` (these two need `needs.sockets` 13), a `list` of rows, and an `object` or `asset` of the game. Its value is kept under its `key` and goes to the plugin's tools exactly as a `controls` panel's does.

```json panel-part
{ "field": { "kind": "curve", "key": "falloff", "label": "Fall-off", "default": { "points": [
    { "x": 0, "y": 1 }, { "x": 1, "y": 0 } ] } } }
```

A `bind` may show a field that keeps one value, a `when` may look at one, and a `Table` or a `Chart` may show a `list` field's rows while the person changes them, each column a field that keeps one value. With no `default`, a `number`, `slider`, `vector`, `colour` or `text` starts with none, as an `object` and an `asset` always do; a `switch` starts off, a `choice` on its first word, a `dial` on 0, a `pad` in its middle, a `range` on the whole slider, a `curve` as a straight line, a `gradient` white, and `flags` and a `list` empty. `button`, `group` and `note` are parts here instead: `Button`, `Section` and `Text`.

## An object's own settings

`settings` shows the settings the Studio itself shows for an object in the scene: the one chosen, or the one a value names.

```json panel-part
{ "settings": "chosen" }
```

```json panel-part
{ "astryx": "VStack", "props": { "gap": 2 }, "children": [
    { "field": { "kind": "object", "key": "lamp", "label": "Lamp" } },
    { "settings": { "key": "lamp" }, "only": ["light", "light_colour", "intensity"] }
] }
```

An object has every setting its game's space gives one, so name the few that matter in `only`, up to 32, in the order to show them: a setting by its key, as the game's tools and scripts name it (`intensity`), or a whole group by its title in the Studio, such as a behaviour's name (`Jump`), a part of the game's shared state or a world's `Sun`. What the object lacks is left out. The view names its object, so it goes inside no part that could cut the name off (one with `height`, `rowHeight` or `isScrollable`, a `ScrollableArea`, a `Carousel` or an `AspectRatio`). What the person changes there is their own change to the game, with one Undo. The panel and its tools are told nothing of it: a tool that needs an object's settings reads the object. A panel, or one page of a popup, shows at most 4 of them.

## Charts

Set `needs.sockets` to 10 or later for `Chart` and `Gauge`.

A `Chart` draws the rows a `Table` takes, so one list a tool writes can fill both. `x` names the field along the bottom, and `series` the fields to draw, each with a `label` and, only where a colour means something in the game, a `colour`. Its `kind` is one of:

- `line`: how numbers change along `x`, a line each.
- `area`: as `line`, filled down to the bottom; with `isStacked` each adds to the one below.
- `bar`: numbers side by side for each `x`; with `isStacked` they pile into one bar.
- `share`: the parts of one whole, from one field, with `x` naming each part.
- `scatter`: a dot for each row at two of its numbers, to see which stand apart.
- `radar`: a shape for each row over three or more numbers, `x` naming the row, to see what each is good at.
- `heat`: a grid of cells coloured by one number, `x` along the bottom and `y` up the side, such as each weapon against each enemy.
- `histogram`: how many rows fall in each part of the range of the number `x` names.

For a chart of any other kind, draw it on a `screen` panel, which is a page of your own that reads the same values.

```json panel-part
{ "astryx": "Chart", "bind": { "rows": "frames" },
  "props": { "kind": "line", "label": "Frame time", "x": "second", "unit": "ms", "xLabel": "Seconds played",
    "series": [ { "field": "cpu", "label": "Processor" }, { "field": "gpu", "label": "Graphics card" } ],
    "limit": 16.7, "limitLabel": "60 frames a second" } }
```

- When every row's `x` is a number, a `line` or `area` chart draws the bottom as a scale, and a `bar` chart stands its bars side by side in that order. Otherwise each row is a name, in the order given.
- A row with no number for a field leaves a gap there. A chart with no rows says so.
- There is one scale up the side, so draw fields measured in different units as two charts. It starts at 0 unless `min` says otherwise, and grows past `min` and `max` when a row is outside them. Bars and areas always reach down to 0, so only a `line` chart can start higher.
- `limit` draws one dashed line across, named by `limitLabel`, such as a budget.
- A `bar` chart draws at most 200 rows and a `share` chart names at most 8, folding the rest into one. Each says how many it left out.
- The person sees every number on hover or with the arrow keys, and can turn the chart into a table.
- A panel, or one page of a popup, draws at most 16 charts.
- With `needs.sockets` 32 or later, `scatter`, `radar`, `heat` and `histogram` are kinds too, and a press opens or picks a row (below). A `scatter` chart puts a dot at two numbers of each row, `x` and a field of `series`, with `name` naming it and `size` as its size. A `radar` chart draws at most 6 rows, each spoke from 0 to the most any row has, so fields in different units go on one. A `heat` chart draws at most 40 columns and rows of cells. A `histogram` counts the rows between round numbers, in about as many bars as `bins` says.

A `Gauge` is one number against its range, which runs from 0 to 100 unless `min` and `max` say otherwise, with the number always in words beside it. `warnFrom` and `badFrom` say where it stops being fine: `badFrom` over `warnFrom` means more is worse (lamps in one room), under it that less is (frames a second). `warnLabel` and `badLabel` say it in the game's own words.

```json panel-part
{ "astryx": "Gauge", "bind": { "value": "lamps_lit" },
  "props": { "label": "Lamps lit at once", "max": 300, "warnFrom": 150, "badFrom": 250, "badLabel": "Too many for a laptop" } }
```

## Live values

Set `needs.sockets` to 11 or later for this section.

A `bind`, a `when`, a tool's `args` and the `key` of a thing to `open` take a key of the panel's own values, or a live path, which has a dot in it:

- `read.<tool>.`: the answer of a tool the layout lists under `reads`.
- `answer.<tool>.`: the last answer of a tool a part of this panel ran, or of an automatic job.
- `chosen.`: the object chosen in the scene.
- `play.`: the game the person plays, in a panel on the `game.play` socket.
- `data.<kind>`: every asset of one of the plugin's own kinds of data, as rows (below).
- `item.`: one item of the list an `each` goes over.

After the root come the names inside the answer, up to 6, such as `read.count_lamps.total`. A path only picks a value out. It does no sums and sets nothing, so let the tool answer what the panel should say, in the words it should say it.

### What a tool reads

`reads`, beside `ui` or `pages`, lists up to 8 of the plugin's `boxed` tools: each is its id, or `{ "tool", "args" }`. Each is handed the panel's values with its `args` on top, as a button's tool is, and only those its `input` schema names reach it. It answers an object. The Studio runs it for the page the person has open: when it opens, after the game, the panel's values or the chosen object change, after each tool a part of the panel runs, and when a Button or an IconButton with `"refresh": true` is pressed. It may read the game and change nothing, and a slow one is stopped and named, and its parts keep what they showed last. A panel's reads share one second. A name the answer doesn't have shows nothing and is named beside the panel, unless a `when` with only a `key` looks at it, or at what it is inside, or that is null.

```json panel
{ "reads": ["count_lamps"],
  "ui": [
    { "astryx": "HStack", "props": { "gap": 2 }, "children": [
      { "astryx": "Badge", "bind": { "label": "read.count_lamps.total" } },
      { "astryx": "Text", "bind": { "children": "read.count_lamps.said" } },
      { "astryx": "IconButton", "refresh": true, "props": { "label": "Count again", "icon": "restart" } }
    ] },
    { "astryx": "Button", "run": "light_lamps", "props": { "label": "Light them all" } },
    { "astryx": "Text", "when": { "key": "answer.light_lamps.lit" }, "bind": { "children": "answer.light_lamps.said" } }
  ] }
```

`answer.<tool>.` is what the tool answered the last press since the panel opened; there is nothing there before one. The object chosen in the scene, in a panel on the `popup` or `tab.objects.item` socket:

- `chosen.id`: its id, as a tool's `object` takes it.
- `chosen.name`: its name in the scene.
- `chosen.kind`: its shape's word, `model` or `object`, as `query_objects` says it.
- `chosen.place`: where it is, in words, such as `12.5, 0, -3`.

The game the person plays, in a panel on the `game.play` socket (`needs.sockets` 31 or later):

- `play.playing`: whether the person plays the game here now.
- `play.seconds`: how long they have played it, in the game's own seconds.
- `play.reports`: what the plugin's own events said, newest first: `{ event, seconds, object, data }` each.
- `play.<event>`: what that event said last, such as `play.weapons_hit.damage`: an event of a contract the plugin provides or uses, by the name the game raises it under, with a reason in `reaches.reads_play`. There is nothing there until the game raises it.

### A part for each item

`each` names a list, and its part is drawn once for every item, up to 500. Inside it, `item.name` is what the item holds under `name`, and `item` the item itself when it is a word or a number. The parts all the `each`s of a page draw come to at most 6000, so a long list beside others goes over fewer items: one is named when a tool answers more than there is room for. The list is a live path, a key a tool writes with `write_panel`, a `list` field's rows, or what a part that keeps several items keeps.

```json panel
{ "reads": ["list_lamps"],
  "ui": [
    { "astryx": "List", "children": [
      { "astryx": "ListItem", "each": "read.list_lamps.lamps", "bind": { "label": "item.name" },
        "slots": { "endContent": [
          { "astryx": "Button", "run": "light_lamps", "args": { "object": { "bind": "item.id" } },
            "props": { "label": "Light it" } }
        ] } }
    ] },
    { "astryx": "EmptyState", "when": { "key": "read.list_lamps.none" }, "props": { "title": "No lamps yet" } }
  ] }
```

A `when` on the same part looks at the item too, so `{ "key": "item.lit" }` leaves out the ones that are off. An `each` repeats at most 20 parts and holds no part that keeps a value, no field, stage or board, no Table, Chart, Compare, TreeList, Lightbox, PictureView, SoundView, Timer or Video, and no other `each`; a layout, or one page of a popup, has at most 8. A Table bound to the rows is quicker for a long list and sorts and scrolls it.

### The plugin's own data assets

Set `needs.sockets` to 32 or later. `data.<kind>` is every asset of one of the plugin's own kinds of data (a `data_kind` among its game parts), by the part's id: one row each, in the order of their names. It fills a Table's or a Chart's rows, or an `each` goes over it, and it changes as soon as an asset does, whoever changed it. No tool runs for it, and it goes under no `reads`.

```json panel
{ "ui": [
    { "astryx": "Grid", "props": { "columns": 3, "gap": 3 }, "children": [
      { "astryx": "ClickableCard", "each": "data.weapon", "open": { "data": { "key": "item.id" } },
        "bind": { "label": "item.name" }, "children": [
          { "astryx": "Picture", "bind": { "asset": "item.picture", "alt": "item.name" } },
          { "astryx": "Text", "bind": { "children": "item.damage" } }
        ] }
    ] },
    { "astryx": "EmptyState", "when": { "key": "data.weapon", "is": [] }, "props": { "title": "No weapons yet" } }
  ] }
```

Each row has:

- `id`: the asset's id, as `open` and a tool that changes it take it.
- `name`: its name.
- `kind`: its kind's whole name, such as `acme.combat.weapon`.
- `picture`: the picture its kind's `picture` field holds, an asset's id.

and each field of the kind under its key: one word, number, or true or false. A vector is words, such as `0, 1.5, 0`, a picture, model, sound or another data asset its id, and long words are cut at 400 characters. A field with no value and no default is there with nothing in it. The names a layout uses are checked when the plugin is, so a field spelt another way is named then.

A number worked out from the fields, such as damage a second, comes from one of the plugin's `boxed` tools under `reads`, which gives each row its asset's `id`.

Another plugin's kind goes by its whole name (`data.acme.combat.weapon`), and so does the game's own (`data.game.weapon`): both need `reaches.reads_game`. Pressing something on a row may send a tool its `item.id`; sending any other field, or the whole row, needs it too. So does a part that runs a tool and shows, or is off, by another field: which rows a person can press it on would tell the tool what they hold.

### What a press sends

An arg in a part's, a menu item's or a table button's `args` may be `{ "bind": "<name>" }`: the value there when it is pressed goes to the tool, and one with nothing in it is left out. The Studio checks it against what the panel shows, so a press that would send something a tool has changed since it was drawn is refused and asks the person to look again. `chosen.name`, `chosen.kind` and `chosen.place` go to a tool only when `reaches.reads_game` says why the plugin reads the game. Every other arg is held to the tool's input when the plugin is checked.

## Rows the person opens, picks and changes

Set `needs.sockets` to 32 or later for this section. It is for a `Table`, a `Chart` and a `Compare`, whose rows come from a tool, from the panel or from `data.<kind>`.

**Open.** `open` on the part opens what the row pressed names: `{ "row": "<field>" }` is that field of it.

**Pick.** With a `key`, a `Table` has a tick on each row and pressing what a `Chart` draws picks its row, up to 64. The key keeps their `id`s as a list, so each row needs an `id`. A button sends it to a tool as any other value, and an `each` goes over it.

**Change.** A column with `edit` is changed where it stands. Over `data.<kind>`, `"edit": true` is enough: the kind says what the field takes, and each change is the person's own edit of the asset with one Undo, as in its form. No tool of the plugin's runs, and `name` renames the asset. For any other rows, `edits` names the tool a change goes to, which is handed `row`, the whole row, `field`, the column's `key`, and `value`, once the Studio has checked the value; it writes the change and its answer shows the rows again. There `edit` is one of the Studio's controls without its key, such as `{ "kind": "number", "min": 0, "max": 100 }` or `{ "kind": "choice", "options": ["light", "heavy"] }`, and `true` is words.

**Sort and find.** `isSortable` lets the person sort by a heading, `sort` is the order it starts in, and `hasSearch` puts a box above that finds rows by any word they show.

```json panel
{ "ui": [
    { "astryx": "Table", "key": "picked", "bind": { "data": "data.weapon" },
      "open": { "data": { "row": "id" } },
      "props": { "isSortable": true, "hasSearch": true, "sort": { "key": "damage", "isDescending": true }, "columns": [
        { "key": "picture", "header": "", "kind": "picture", "width": 48 },
        { "key": "name", "header": "Weapon", "edit": true },
        { "key": "damage", "header": "Damage", "edit": true }
      ] } },
    { "astryx": "Chart", "bind": { "rows": "data.weapon" }, "open": { "data": { "row": "id" } },
      "props": { "kind": "scatter", "label": "Balance", "x": "reach", "xLabel": "Reach", "name": "name",
        "series": [ { "field": "damage", "label": "Damage" } ] } }
  ] }
```

`Compare` shows two to 4 rows side by side, and the person chooses which: `model` names the field that holds a model, drawn at one scale and turned together, `picture` the one that holds a picture, and `fields` the numbers and words under them. What differs is marked, and `better` says which way is better. Its `key` keeps the `id`s chosen, and it starts with the first two rows.

**Show what is picked elsewhere.** `pickedIn` on a `Chart` or a `Compare` is the `key` of a part that picks from the same rows: it shows only those, and all of them while none is picked. A `Compare` with it has no `key`, and starts with the first 4 picked.

```json panel
{ "ui": [
    { "astryx": "Compare", "key": "beside", "bind": { "rows": "data.weapon" },
      "props": { "label": "Weapons side by side", "model": "model", "picture": "picture", "fields": [
        { "field": "damage", "label": "Damage", "better": "more" },
        { "field": "reach", "label": "Reach", "unit": "m" }
      ] } }
  ] }
```

## One clock for several viewers

Set `needs.sockets` to 32 or later. A `Clock` is a play button, a bar to drag and a speed, `seconds` long, and its `key` is its name. A stage, a `SoundView`, a `PictureView` or a `line` or `area` `Chart` with `"clock": { "of": "<that key>" }` beside its other keys reads its time: a stage's model moves, a sound plays, a picture's frames step and a chart draws a line at that second of its `x`. Playing it or dragging any one of them moves them all. `starts` is the second of the clock a sound starts at, and the frames of a picture with no `fps` are spread over the clock's length. `fps` steps it a frame at a time, and `marks` name moments on its bar.

The key keeps the second it last stood still at, and the second it is at when any of the plugin's tools runs, so a button beside it hands a tool the moment the person sees.

```json panel
{ "ui": [
    { "field": { "kind": "asset", "key": "whoosh", "label": "Sound", "kinds": ["sound"] } },
    { "astryx": "Clock", "key": "swing", "props": { "label": "Swing", "seconds": 0.8, "loop": true, "fps": 30,
      "marks": [ { "value": 0.3, "label": "Hit starts" }, { "value": 0.42, "label": "Hit ends" } ] } },
    { "astryx": "SoundView", "clock": { "of": "swing" }, "bind": { "asset": "whoosh" }, "props": { "label": "Whoosh" } }
  ] }
```

A stage beside a `Clock` follows it in place of a clock of its own and shows no bar. A live game on a stage plays and holds with the clock, always forwards and at its own pace. Dragging the clock moves only what the stage's try-out draws, and playing on from there starts the game's try-out again. The person's own game never moves with it, and no tool runs as it plays.

## Looking closely at a picture or a sound

A `PictureView` is a picture the person looks into: they zoom, move it, see one channel or its see-through parts, and repeat it three by three to check its edges, with the pixel under the pointer and its colour in words. `beside` is a second picture, drawn over the first up to a line the person drags. A picture of frames says its `columns` and `rows`, and plays them at `fps`. `bar` chooses how much of its bar shows.

A `SoundView` is a sound as its wave, with play, a bar to drag, repeat and `marks` in seconds. With a `key` the person drags over a part of it, and the key keeps `{ "from", "to" }` in seconds, or `null` for none.

```json panel
{ "ui": [
    { "field": { "kind": "asset", "key": "texture", "label": "Texture", "kinds": ["picture"] } },
    { "astryx": "PictureView", "bind": { "asset": "texture" }, "props": { "label": "The texture", "height": 320, "isTiled": true } },
    { "field": { "kind": "asset", "key": "sound", "label": "Sound", "kinds": ["sound"] } },
    { "astryx": "SoundView", "key": "part", "bind": { "asset": "sound" }, "props": { "label": "The part to keep" } }
  ] }
```

## Tools of the plugin's own on a viewer, a chart or a table

Set `needs.sockets` to 32 or later. `tools` beside a part's `props` puts the plugin's own buttons, switches, sliders and readings round it. They are the ones a stage's `tools` takes, which SOCKETS.md lists: `button`, `switch`, `slider`, `number`, `choice`, `colour`, `menu` or `readout`, each with its `icon`, `shortcut`, `place` (`bar`, `top`, `left` or `right`), `group` and `when`. The Studio draws them.

```json panel
{ "ui": [
    { "astryx": "Chart", "key": "picked", "bind": { "rows": "data.weapon" },
      "props": { "kind": "scatter", "label": "Balance", "x": "reach", "xLabel": "Reach", "name": "name",
        "series": [ { "field": "damage", "label": "Damage" } ] },
      "tools": [
        { "kind": "slider", "key": "by", "label": "Change by", "min": 1, "max": 50, "default": 10, "unit": "%" },
        { "kind": "button", "label": "Strengthen", "icon": "spark", "shortcut": "Shift+S",
          "tool": "strengthen", "args": { "field": "damage" }, "when": { "key": "picked" } },
        { "kind": "button", "label": "Let go", "icon": "close", "does": "clear", "when": { "key": "picked" } },
        { "kind": "readout", "key": "said", "label": "Last change", "place": "top" }
      ] }
  ] }
```

A tool's value is the panel's own, kept under its `key`. Any part shows it with `bind`, a `when` may look at it, and every tool of the plugin's is handed it, so `strengthen` above gets `picked`, `by` and `field`. A `readout` and a `when` name any value the panel shows, a live one such as `read.count.total` too. There is no `in`.

`tool` runs one of the plugin's tools with the panel's values and `args` on top, as a Button's `run` does. A `Clock`'s key holds the second it stands at as the tool is pressed, so a tool can add a mark at the moment the person sees. `does` asks something of the part itself, and takes no `args` there:

| Part | `does` |
| --- | --- |
| Chart | `play` (with a `clock`), `pause` (with a `clock`), `restart` (with a `clock`), `clear` (with a `key`) |
| Clock | `play`, `pause`, `restart`, `forward`, `back` |
| Compare | `frame` (with a `model`), `grid` (with a `model`), `wireframe` (with a `model`), `bones` (with a `model`), `view:<name>` (with a `model`), `clear` (with a `key`) |
| PictureView | `frame`, `play` (with a `clock`, or `columns` and `rows`), `pause` (with a `clock`, or `columns` and `rows`), `restart` (with a `clock`, or `columns` and `rows`), `forward` (with a `clock`, or `columns` and `rows`), `back` (with a `clock`, or `columns` and `rows`) |
| SoundView | `play`, `pause`, `restart`, `clear` (with a `key`) |
| Table | `clear` (with a `key`) |

- `back` holds it and goes back one frame.
- `bones` shows or hides the model's bones.
- `clear` lets go the rows picked, or the part of a sound dragged over.
- `forward` holds it and goes on one frame.
- `frame` shows all of it again, as it first stood.
- `grid` shows or hides the floor's grid.
- `pause` holds what is playing.
- `play` plays what is stopped, and holds what is playing.
- `restart` starts again from the beginning.
- `view:<name>` goes to the camera view of that name, one of the viewer's `views`.
- `wireframe` shows or hides the model's wires.

A Compare's camera views are `Front`, `Side` or `Top`. A `point`, a `direction`, a `line` and a button with `pointer` need a place in a scene, so they go on a stage. A part an `each` repeats takes no `tools`.

## The board

A board is the canvas the Studio's Style editor is drawn on, for the plugin's own things: it pans and zooms over a dot grid, sorts its cards into groups that lay themselves out, keeps a card where the person drags it, and takes sticky notes and pins. The Studio draws it from its one board, so it looks and works as the Style editor does (Tab goes through the cards, Enter opens one, the arrow keys pan, F fits everything, + and - zoom) and brings no code. A board holds up to 500 cards.

- `layout` on the board or a group is `grid`, `columns`, `row`, `free`, `tree`. Grid is the default. Columns keep empty drop targets, and a board's `move` tool handles a drop into another column. Free cards can set a group-relative `position` with non-negative integer `x` and `y`. Tree cards can name a root card in their own group with `parent`, one level deep.
- `sort` and `filter` enable the person's controls, whose choices are remembered for that board. Sort fields are `title`, `line`, `group`, `mark`. Filter fields are `group`, `mark`.
- `search: true` lets the person dim cards and jump to the next match. The minimap appears for big boards and `minimap` can turn it on or off. `start` gives the initial `{ zoom, pan: [x, y] }`, with zoom from 0.3 to 2.2 and pan in screen pixels.
- `bind.view` names a value a tool can write with `write_panel` to fit everything (`{ "fit": true }`) or go to one card (`{ "card": "its-id" }`). Include a distinct optional `request` string to repeat a command. Set the value to `null` to clear it.

```json panel-part
{ "board": "sorting", "label": "Sprites", "height": 520, "notes": true,
  "groups": [ { "id": "heroes", "title": "Heroes", "icon": "user" },
              { "id": "foes", "title": "Foes" } ],
  "cards": [ { "id": "fox", "group": "heroes", "title": "Fox", "line": "32 x 32", "picture": "pictures/fox.png" },
             { "id": "crow", "group": "foes", "title": "Crow", "asset": "crow" } ],
  "bind": { "marks": "checked", "rules": "look" },
  "rules": { "title": "The look", "add": "add_rule", "check": { "run": "check_sprites", "label": "Check every sprite" } },
  "strip": { "title": "References", "pictures": [ { "picture": "pictures/mood.jpg", "caption": "Mood" } ], "add": "import_reference" },
  "menu": [ { "label": "Make it match", "icon": "sparkles", "run": "match_sprite" } ],
  "move": "regroup_sprite" }
```

- `board` (needed): the key what the person does on it is kept under for the game: where each card was moved, the notes and pins and the card chosen. The plugin's tools get it with the panel's other values.
- `label`: what a screen reader calls it. `height`: how high it is drawn, from 240 to 1200 pixels.
- `groups`: at most 24 `{ id, title, icon }`, each laid out in its own frame, wrapping into rows.
- `cards`: at most 500 `{ id, group, title, line, picture, asset, icon, mark, why }`, each in a group the board has, and with the fields its `look` or `body` shows (below). A card's picture is `picture`, a file in the plugin's folder (.png, .jpg, .jpeg, .webp, at most 4 MB and 4096 pixels a side), or `asset`, one of the game's assets by its id: never an address. A card with no `group` gives a `position` of its own on the board. `mark` is `off`, `warning` or `ok`, with `why` in words its tooltip shows.
- `items`: frames, arrows, shapes, words and drawings beside the cards (below). `sketch: true` lets the person draw their own.
- `bind`: `{ "groups" | "cards" | "items" | "marks" | "values" | "rules" | "strip": "<key>" }` shows a value the plugin's tools write with `write_panel` instead of the file's own. `marks` is `{ "<card>": { "mark", "why" } }`, `values` is `{ "<card or item>": { "<value>": 60 } }`, `rules` is `{ "swatches", "lines" }`. Everything the panel keeps (its cards, items, marks, rules, and the person's moves, notes, pins and drawing) shares its 64 KB, so keep bound cards lean: 500 cards with a short id, group and title, each marked, and 100 of them moved take about 40 KB.
- `rules`: a rules card with `title`, at most 24 `swatches` (`{ name, hex }`) and 40 rule `lines`, an "Add a rule" box whose `add` tool gets the words as `text`, and a `check` button (`{ run, label }`) whose tool writes the bound `marks`.
- `strip`: a row of at most 40 `pictures` (`{ picture | asset, caption }`) with an Add button whose `add` tool imports one.
- `menu`: at most 12 `{ label, icon, run, args }` a card's menu runs, each handed the card as `card` on top of the panel's values.
- `move`: the tool a card dragged into another group runs, handed `card` and `group`; the card stays where it was until the tool writes the cards again.
- `notes`: `true` lets the person add sticky notes (at most 200) and pins on a card's picture (at most 500). A pin's note goes to the chat with their next message.
- `when`: as a part's.

Pressing a card chooses it; pressing it again opens its asset in the viewer. A tool a press runs that changes the game is one change, which one Undo takes back; what it writes only into the panel is not. Moving a card or a note, and adding or removing one, is the person's own, undone on the board with ⌘Z. The board's key is theirs too: a tool's `write_panel` never changes it, and the Studio keeps what it holds whatever the tool wrote there. The assistant reads the board as data with `read_plugin_panels` and moves cards, adds notes and pins and draws items with `edit_plugin_board`, with the same changes as the Style editor's `edit_style_canvas`; its changes are not on the person's ⌘Z, and it never changes or takes off the person's own notes and items. `cashel-studio plugin check` refuses a board over its limits, a card in a group the board hasn't, and a picture that isn't in the folder.

### Board actions

- `add` names the tool called when someone chooses an asset from the Library or current game in Add assets beside the board. Drag it onto the canvas or press it in the shelf. It receives `asset`, the asset's id, and `group` when dropped on one of this board's groups.
- `rename` takes `card`, `field` (`title` or `line`) and `text`. Double-click that field to edit it, or use F2 for the title and Shift+F2 for the subtitle. The title takes 80 characters and the subtitle takes 160.
- `menu` entries with `many: true` receive `cards`, one or more distinct card ids. Shift-click or Shift-drag on empty space to select them. A menu without `many` still receives one `card`.
- `buttons` takes up to 2 `{ label, icon, run, args, mark }`. A button receives `card`. The optional `mark` shows the button only on cards with that mark.
- `keys` takes up to 8 `{ key, label, run, args }`. Use Delete, a letter or digit. Each key receives `cards` from the board's selection. Modifier combinations stay with the Studio.
- A card can give `open: { "page": "details", "chosen": "row-12" }` to open an item in this plugin's popup. Its picture or asset is also available from the chosen card's bar.

`read_plugin_panels` includes the board's action definitions. The assistant calls the same tool with the same arguments. Each selection sends one tool call, so a change to the game has one Undo.

### How a card looks

Set `needs.sockets` to 12 or later for looks, sizes, bodies, items and drawings.

`look` picks how the Studio draws a card. Every look shows the card's `title` and `line`, in light and dark and in every theme. A field its look doesn't show is refused.

- `picture`: A picture over the title and line. The card with no `look`. Takes `picture`, `asset` or `icon`.
- `stat`: A big number with what it is, and a bar when it gives `progress`. Needs `value`. Also takes `progress` or `icon`.
- `list`: The title over up to six rows, each a label with a value. Needs `rows`. Also takes `icon`.
- `person`: A face or initials beside a name, a line and badges. Takes `picture`, `asset` or `badges`.
- `swatch`: Colours with their names. Needs `swatches`.
- `quote`: A few words in large type, with who said them as the title. Needs `quote`.
- `audio`: A play button and the sound's wave. Takes `sound` or `asset`.
- `row`: One low row: a small picture or icon, the title, badges and a value. Takes `picture`, `asset`, `icon`, `value` or `badges`.

For a card of your own, give it a `body` of parts, with a `draw` part for any shape.

- `value` is a number, or words of at most 16 characters. `progress` is from 0 to 100.
- `rows` holds up to 6 `{ label, value, icon }`.
- `badges` holds up to 4 `{ label, tone }`, each tone one of a Badge's variants.
- `swatches` holds up to 12 `{ name, hex }`.
- `quote` takes up to 280 characters.
- `sound` is a file in the plugin's folder (`.ogg`, `.mp3`, `.wav`) of at most 8 MB and 5 minutes, and `asset` a sound of the game's. It plays when the person presses play, and stops when another starts.
- `size` is `small` (120 x 120 pixels), `medium` (176 x 176 pixels), `wide` (366 x 176 pixels). `medium` is the size a card has without one, and `wide` is two of them and the space between. A `row` card is 48 pixels high at any size, and shows its badges only when it is `wide`.

```json panel-part
{ "board": "cast", "cards": [
  { "id": "mara", "group": "cast", "look": "person", "title": "Mara", "line": "Keeper of the light", "badges": [ { "label": "Ally", "tone": "green" } ] },
  { "id": "oil", "group": "cast", "look": "stat", "title": "Lamp oil", "value": "12 of 40", "progress": 30, "size": "small" },
  { "id": "day", "group": "cast", "look": "list", "title": "Her day", "size": "wide", "rows": [ { "label": "Light the lamp", "value": "18:00" }, { "label": "Walk the wall", "value": "21:00" } ] } ],
  "groups": [ { "id": "cast", "title": "Cast" } ] }
```

### A card body of your own

`body` draws the whole card in place of a look. It is a list of the parts a panel is made of, held to the same rules. A body holds at most 24 parts, 4 deep.

- Astryx parts that lay out and show: VStack, HStack, Stack, StackItem, Center, Grid, Text, Heading, Badge, Icon, ProgressBar, Avatar, Divider, StatusDot. A card is pressed and dragged whole, so a body holds no controls.
- The Studio's own, each named by its key: `text`, `swatch` (with `name` or `when`), `picture` (with `height`, `label` or `when`), `asset` (with `height`, `label` or `when`), `draw` (with `height`, `label` or `when`). A `picture` is from 16 to 240 pixels high and a `draw` from 16 to 1200.
- `values` holds up to 16 of the card's own numbers, words and `true` or `false`. A part shows one with `bind`, a `swatch` with `{ "of": "<value>" }`, and `when` reads them too.
- A board's `bind.values` names a value a tool writes as `{ "<card>": { "<value>": 60 } }`. The card changes and the rest of the board stays as it is. Each keeps the kind it started as.

```json panel-part
{ "board": "party", "groups": [ { "id": "party", "title": "Party" } ], "bind": { "values": "party_now" },
  "cards": [ { "id": "fox", "group": "party", "title": "Fox", "size": "wide",
    "values": { "strength": 40, "mood": "Wary", "coat": "#c8643c" },
    "body": [ { "astryx": "HStack", "props": { "gap": 3 }, "children": [
      { "astryx": "Avatar", "props": { "name": "Fox" } },
      { "astryx": "VStack", "props": { "gap": 1 }, "children": [
        { "astryx": "Heading", "props": { "level": 4 }, "children": "Fox" },
        { "astryx": "Badge", "bind": { "label": "mood" } } ] } ] },
      { "astryx": "ProgressBar", "props": { "label": "Strength" }, "bind": { "value": "strength" } },
      { "swatch": { "of": "coat" }, "name": "Coat" } ] } ] }
```

### Frames, arrows, shapes and words

`items` puts these on the board beside its cards, each `{ id, kind, ... }` with an id no card has. The Studio draws them in the theme.

- `frame`: a named area; the cards, notes and items `in` it move with it. Needs `x`, `y`, `w`, `h` or `text`. Also takes `tone`. A board takes up to 40.
- `arrow`: a line from one card, item or point to another, with a label if wanted; it carries no data. Needs `from` or `to`. Also takes `text`, `tone`, `dashed`, `curved`, `head` or `tail`. A board takes up to 200.
- `shape`: a rect, rounded, ellipse, diamond or line, outlined or filled; draw any other as a `drawing`. Needs `shape`, `x`, `y`, `w` or `h`. Also takes `text`, `tone`, `fill`, `dashed`, `flip` or `in`. A board takes up to 200.
- `text`: words in the theme's heading, body or label type. Needs `text`, `x` or `y`. Also takes `style`, `w`, `tone` or `in`. A board takes up to 200.
- `drawing`: a drawing made of steps, whose numbers may follow its `values`. Needs `draw`, `x`, `y`, `w` or `h`. Also takes `text`, `values` or `in`. A board takes up to 24.

- `x`, `y`, `w` and `h` are whole board pixels. A frame is at least 120 wide and tall, and the rest at least 8.
- `in` puts an item in a frame item by its id. Its `x` and `y` then count from the frame's top left corner, so moving the frame carries it. A card goes in one the same way, with `in` and a `position` in place of `group`. Frames don't go in frames.
- `from` and `to` are each a card's or an item's id, or a place, `{ "x", "y" }`. An arrow follows what it joins.
- `head` and `tail` are `none`, `arrow`, `dot` or `diamond`. An arrow has the head `arrow` and no tail unless it says otherwise.
- `tone` is `blue`, `yellow`, `green`, `red`, `purple` or `grey`. Without one an item takes the theme's plain colour.
- `shape` is `rect`, `rounded`, `ellipse`, `diamond` or `line`. Draw any other as a `drawing`.
- `style` is `heading`, `body` or `label`.
- `text` takes up to 60 characters, and up to 300 in a `text` item.
- `sketch: true` lets the person draw their own from the board's tool bar, and the assistant with `edit_plugin_board`. What they draw is kept with their notes, so a tool's write never takes it off.

```json panel-part
{ "board": "level", "sketch": true, "notes": true, "cards": [
    { "id": "key", "title": "Brass key", "in": "hall", "position": { "x": 24, "y": 56 }, "size": "small" } ],
  "items": [
    { "id": "hall", "kind": "frame", "text": "Hall", "x": 0, "y": 0, "w": 320, "h": 240, "tone": "blue" },
    { "id": "cellar", "kind": "frame", "text": "Cellar", "x": 460, "y": 0, "w": 320, "h": 240, "tone": "green" },
    { "id": "door", "kind": "shape", "shape": "diamond", "in": "cellar", "x": 100, "y": 80, "w": 120, "h": 90, "text": "Locked", "fill": true },
    { "id": "way", "kind": "arrow", "from": "key", "to": "door", "text": "opens", "dashed": true },
    { "id": "name", "kind": "text", "style": "heading", "text": "The old lighthouse", "x": 0, "y": -60 } ] }
```

## Drawings

A drawing is a list of steps the Studio draws in the theme, crisp at any zoom. It is data: the Studio reads each step by its fields and refuses one it doesn't know. Set `needs.sockets` to 12 or later. It goes in three places:

- in a panel, `{ "draw": { ... }, "height": 240, "label": "Skill tree" }`, following the panel's values, live ones such as `read.count_lamps.total` too;
- in a card's `body`, the same part, following the card's `values`;
- on a board, an item of the kind `drawing` with `draw`, `x`, `y`, `w` and `h`, following its own `values`.

`{ "w", "h", "steps" }` says how big it is in its own units, and it is scaled to fit where it is shown. `label` is what a screen reader calls it. The steps, each `{ "step": "<name>", ... }`, with what each needs in bold:

- `path`: Straight and curved lines, one after another. Takes **`d`** (commands, starting with a move: `["M", x, y]`, `["L", x, y]`, `["Q", x1, y1, x, y]`, `["C", x1, y1, x2, y2, x, y]`, `["Z"]`), `fill` (a colour), `stroke` (a colour), `width` (a number from 0 up), `dashed` (`true` or `false`).
- `rect`: A rectangle from its top left corner. Its corners take the theme's radius unless `r` says otherwise. Takes **`x`** (a number), **`y`** (a number), **`w`** (a number from 0 up), **`h`** (a number from 0 up), `r` (a number from 0 up), `fill` (a colour), `stroke` (a colour), `width` (a number from 0 up), `dashed` (`true` or `false`).
- `circle`: A circle around `x`, `y`. Takes **`x`** (a number), **`y`** (a number), **`r`** (a number from 0 up), `fill` (a colour), `stroke` (a colour), `width` (a number from 0 up), `dashed` (`true` or `false`).
- `line`: A straight line from `x1`, `y1` to `x2`, `y2`. Takes **`x1`** (a number), **`y1`** (a number), **`x2`** (a number), **`y2`** (a number), `stroke` (a colour), `width` (a number from 0 up), `dashed` (`true` or `false`).
- `polyline`: Straight lines through `points`, joined back to the first when `closed`. Takes **`points`** (two or more points, `[[x, y], ...]`), `closed` (`true` or `false`), `fill` (a colour), `stroke` (a colour), `width` (a number from 0 up), `dashed` (`true` or `false`).
- `text`: One line of words in the theme's own type, resting on `y`. Takes **`x`** (a number), **`y`** (a number), **`text`** (words, at most 80 characters), `size` (`label`, `body`, `heading`), `align` (`start`, `middle`, `end`), `fill` (a colour).
- `image`: A picture, kept in its shape inside the box: `picture`, a file in the plugin's folder, or `asset`, one of the game's assets. Takes **`x`** (a number), **`y`** (a number), **`w`** (a number from 0 up), **`h`** (a number from 0 up), `picture` (a file in the plugin's folder), `asset` (one of the game's assets, by its id).
- `group`: More `steps`, turned by `turn` degrees and scaled by `scale` around their own 0, 0, then moved by `move`. Takes **`steps`** (a list of steps), `move` (a point, `[x, y]`), `scale` (a number from 0 up), `turn` (a number).

Every step also takes `opacity` (a number) and `when` (`{ "key", "is" }` or `{ "key", "not" }`: draws the step only while a value is, or isn't, one thing).

- A colour is one of the theme's (`text`, `muted`, `accent`, `border`, `surface`, `blue`, `yellow`, `green`, `red`, `purple`, `grey`, `blue-soft`, `yellow-soft`, `green-soft`, `red-soft`, `purple-soft`, `grey-soft`), or the `#RRGGBB` of a swatch the board's rules card shows. A step with no `stroke` and no `fill` is drawn in `text`.
- A number may follow a value: `{ "of": "strength", "times": 0.6, "plus": 20, "least": 20, "most": 80 }`, where all but `of` may be left out. A text shows one with `{ "of": "strength" }`.
- A drawing has at most 200 steps and 1000 points between its paths and polylines, and groups nest at most 4 deep.
- `read_plugin_panels` shows a drawing as its steps, and `write_panel` changes one a board or tool binds.

```json panel-part
{ "board": "skills", "bind": { "values": "skills_now" }, "items": [
  { "id": "wheel", "kind": "drawing", "text": "Stats", "x": 0, "y": 0, "w": 240, "h": 240,
    "values": { "speed": 70, "luck": 40 },
    "draw": { "w": 200, "h": 200, "steps": [
      { "step": "circle", "x": 100, "y": 100, "r": 80, "stroke": "border" },
      { "step": "line", "x1": 100, "y1": 100, "x2": 100, "y2": { "of": "speed", "times": -0.8, "plus": 100 }, "stroke": "accent", "width": 6 },
      { "step": "line", "x1": 100, "y1": 100, "x2": { "of": "luck", "times": 0.8, "plus": 100 }, "y2": 100, "stroke": "green", "width": 6 },
      { "step": "text", "x": 100, "y": 196, "text": { "of": "speed" }, "align": "middle", "size": "label" } ] } } ] }
```

## Cards over the plugin's own place

Set `needs.sockets` to 9 or later for this section, searches, files, links and the parts they name.

`Dialog`, `AlertDialog`, `Popover`, `HoverCard`, `ContextMenu` and `Lightbox` open over the page the plugin is showing, inside its popup. They never cover the popup's name, switch and close button, the chat or another window, and in a tab they stay inside the plugin's own section. A `Dialog` and an `AlertDialog` carry the plugin's name, so nobody takes them for a question of the Studio's own. Only the person opens one: each is a button in the panel, and a tool can't open or close it.

```json panel-part
{ "astryx": "Dialog",
  "props": { "button": { "label": "New river", "icon": "plus" }, "title": "New river" },
  "children": [ { "astryx": "TextInput", "key": "river_name", "props": { "label": "Name" } } ],
  "slots": { "footer": [ { "astryx": "Button", "run": "make_river", "props": { "label": "Make it", "variant": "primary" } } ] } }
```

```json panel-part
{ "astryx": "AlertDialog", "run": "clear_rivers",
  "props": { "button": { "label": "Clear them all", "variant": "destructive" },
    "title": "Clear every river?", "description": "One Undo brings them back.",
    "actionLabel": "Clear them", "actionVariant": "destructive" } }
```

- `Dialog` holds any parts, words and stages as its `children`, and its buttons in the `footer` slot. A button in the footer closes it when pressed; one in its `children` leaves it open.
- `AlertDialog` runs its `run` tool when the person presses `actionLabel`, and nothing when they press Cancel or Escape. It is the plugin's own question. A tool that needs the person's yes still gets the Studio's question afterwards (`ask_person`), which no plugin can stand in for.
- `Popover` holds any parts beside its button. A press outside it or Escape closes it.
- `HoverCard` shows its `content` slot while the pointer or the keyboard is on its `children`. The card is for reading: put parts that open something in a `Popover`.
- `ContextMenu` gives its `children` a right-click menu from `items`, shaped as `DropdownMenu`'s.
- `Lightbox` shows at most 24 pictures big, one at a time. Leave out `button` to show them small on the panel, each opening the big view.
- `Toast` draws nothing on the panel. Give its `body` in `bind`: each time a tool writes new words there, they show once in the Studio's notice after the plugin's name, at most 200 characters, in place of the plugin's last line there. Write an empty string to clear it, so the same words can show again.

Escape closes the card on top. A card inside a `HoverCard` is refused, and so is a board or split panes inside any of them.

## Finding rows as the person types

`Typeahead` picks one row, `Tokenizer` several, and `ComplexSelector` one from a list that opens under a button. Each finds its rows in one of two ways:

- `props.options`: a list in the file, which the Studio narrows as the person types. What is picked is kept as the option's value.
- `search`: the id of one of the plugin's `boxed` tools. The Studio runs it as the person types and shows the rows it answers. What is picked is kept as `{ value, label }`.

```json panel-part
{ "astryx": "Typeahead", "key": "species", "search": "find_species", "args": { "kind": "fish" },
  "props": { "label": "Species", "placeholder": "Type a name" } }
```

The tool gets the panel's values, the part's `args` and the words typed so far as `search` (at most 200 characters). It answers `{ "rows": [ { "value": "trout", "label": "Brown trout", "icon": "search", "detail": "Rivers" } ] }`, best first, at most 64 rows. Each row needs a `value` and a `label`, each value once; `icon` is one of the icons below, and a row takes nothing else.

The Studio waits 250 ms after the last key, runs one search at a time and drops an answer the person has typed past. A search only reads: a call that changes or plays the game, makes an asset, picks a file or asks the person something is refused, and what the tool writes to its store or its panels is not kept. It has 1000 ms to look. Once that is spent its calls to the Studio are refused, so answer with the rows found so far. A tool that never answers is stopped, and the person is told why.

`PowerSearch` builds filters from the `fields` in its props and keeps them as a list of at most 32, such as `[ { "field": "depth", "op": "at_least", "value": 3 } ]`. The plugin's tools get them with the panel's other values and do the finding. Each field has a `key`, a `label` and what it `is`:

- `text`: the value is words. Its `op` is `contains`, `is`.
- `one_of`: the value is one of the field's `options`. Its `op` is `is`, `is_not`.
- `number`: the value is a number, held to the field's `min` and `max` when it gives them. Its `op` is `is`, `at_least`, `at_most`.
- `range`: the value is `[ low, high ]` between the field's `min` and `max`, which it needs. Its `op` is `between`.

```json panel-part
{ "astryx": "PowerSearch", "key": "filters",
  "props": { "label": "Find rivers", "fields": [
    { "key": "name", "label": "Name", "is": "text" },
    { "key": "kind", "label": "Kind", "is": "one_of", "options": [ "stream", "river" ] },
    { "key": "depth", "label": "Depth", "is": "range", "min": 0, "max": 40 } ] } }
```

## Files, pictures and links

`FileInput` opens the Studio's own file picker and hands the one file picked to one of the plugin's `boxed` importers. The picker offers the endings that importer's `accepts` lists in the manifest, and the manifest says why in `reaches.picks_files`. The importer's `run(input)` gets the panel's values and the part's `args` as `input.arguments`, and the file as `input.handed.file`: `{ name, ending, size, text }` for a text file, or `data` in base64 in place of `text` for any other. A file is at most 4 MB. Neither the panel nor the importer learns where the file is on the person's computer. What the importer changes in the game is one change, which one Undo takes back.

```json panel-part
{ "astryx": "FileInput", "importer": "rivers_csv", "props": { "label": "Rivers from a file" } }
```

`Thumbnail` shows one small picture: `picture`, a file in the plugin's folder, or `asset`, one of the game's assets by its id. Neither it nor a `Lightbox` ever loads an address.

A panel, or one page of a popup, holds at most 2 `Compare`s (each draws its models live), 4 `PictureView`s (each holds the whole of its picture; a Picture shows a small one), 8 `SoundView`s (each holds the whole of its sound). One that follows what the person chooses, by a `bind`, does the work of many.

`Picture` and `Video` are as wide as the panel. Set `needs.sockets` to 19 or later for them. Put their files in the plugin's folder, such as `pictures/` and `videos/`, and name each by its place there. A picture is a PNG, JPEG or WebP file of at most 4 MB and 4096 pixels a side. A video is an MP4 (H.264) or WebM (AV1) file of at most 16 MB, 30 seconds and 4096 pixels a side, with no sound. A picture that moves is refused: save it as a video. A file that fails its check draws as a plain empty box and is named under the panel, so run `cashel-studio plugin check` first, which reads each one a panel names.

- `alt` says what the picture or video shows, for a person who can't see it and for the assistant, which reads these words and not the picture. Say what matters in it, "The river before and after carving", not "a picture". A plugin whose pictures have no words can't be published.
- A `Video` plays by itself, silently, while it is in sight on the open page, and stops when the person opens another page, scrolls it away or closes the popup. They can pause it. `poster` is its first picture as a still file: it shows until the video plays, in its place when the computer asks for less motion, and when the video can't play. MP4 (H.264) plays on the most computers.
- To show a picture a tool made or chose, `bind` `picture`, `asset` or `video` to a value the tool writes or answers: a file's place in the plugin's folder or an asset's id, never an address.

```json panel-part
{ "astryx": "VStack", "props": { "gap": 3 }, "children": [
    { "astryx": "Picture", "props": { "picture": "pictures/river-before-after.png", "alt": "The river before and after carving", "caption": "Before and after" } },
    { "astryx": "Video", "props": { "video": "videos/carve.mp4", "poster": "pictures/carve.png", "alt": "A river being drawn across a hill", "loop": true } }
] }
```

`Link` and `Citation` open what `open` names when pressed, and so do a `Thumbnail`, a `Button` and an `IconButton` without `run`. `open` is one of:

- `{ "page": "details", "chosen": "row-12" }`: one of the popup's pages, at an item. `chosen` can be left out;
- `{ "asset": "<id>" }`: one of the game's assets, in its viewer, or a data asset, in its editor;
- `{ "object": "<id>" }`: an object of the scene, chosen in it;
- `{ "file": "<id>" }`: one of the game's files, in the Files window;
- `{ "data": "<id>" }`: one of the game's data assets, such as a weapon, in its form;
- `{ "site": "https://..." }`: a web address.

An asset, object or file can also be named by a value the panel holds, `{ "asset": { "key": "found_asset" } }`: words a tool writes, or a row the person picked. A file is named by its place in the game, such as `scripts/door.luau`.

A web address is written in full in the panel's file, starts with `https://` and is on a site the manifest's `reaches.sites` names with a reason. The Studio shows the person the whole address and opens it in their own browser only when they say yes. A tool can't write an address into a link.

```json panel-part
{ "astryx": "HStack", "props": { "gap": 2 }, "children": [
    { "astryx": "Thumbnail", "props": { "asset": "heron", "label": "Heron" }, "open": { "asset": "heron" } },
    { "astryx": "Link", "children": "The bridge in the scene", "open": { "object": "bridge" } },
    { "astryx": "Citation", "props": { "number": 1, "title": "How rivers bend" }, "open": { "site": "https://example.org/rivers" } }
] }
```

## Rich table cells and tree items

Set `needs.sockets` to 7 or later to use these features, and to 27 or later for a picture beside a cell's words.

`Table` takes plain row objects. Use `kind` on a column to choose how its value is drawn.

- `text` shows the cell as words. This is the default. Set `pictureKey` to the row field with a relative PNG, JPEG or WebP path inside this plugin to draw that small picture before the words.
- `badge` shows the cell's text with a kit `Badge` variant. Give a `tones` map such as `{"Calm":"teal","Wary":"yellow"}` or a `toneKey` naming the row field with the variant. An unknown variant uses `neutral`.
- `avatar` shows a round first letter without the words. To use a picture, set `pictureKey` as for `text`. The letter also covers missing pictures.
- `meter` shows values from 0 to 1 with a progress bar and a percentage.
- `actions` takes one or two `buttons`, each with `label`, `run` and optional `icon` and `args`. Give action columns in the layout's `props.columns`. On press the tool receives its fixed `args` and the current row as `row`. Give the tool an input schema with a `row` object: a tool only receives what its schema names.
- `mono` shows the cell in the code typeface.
- `picture` shows one of the game's assets by its id as a small picture, `colour` a colour with its hex, and `check` a tick for `true` (from sockets 32). `assetKey` beside `text` or `avatar` is the row field with an asset's id to draw before the words, and `unit` goes after a number.

Use `bind.data` for a live table of up to 5,000 rows. A panel with bound rows can keep up to 1 MB of values. Rows have a fixed height, and long text is cut short.

`TreeList` items can include `icon` and `badge` such as `{"label":"Leads nowhere","tone":"warning"}`. The selected item's id under the tree's `key` can drive `when` and can fill a text binding. A tree with no selection keeps `null`, which a tool whose schema takes only text there isn't given, and a tool in Luau, which has no null, clears one with `""`.

`Colour` keeps an opaque `#RRGGBB` value. Its optional `swatches` each have a `label` and `hex`. The Studio provides the hex box and system picker. `Section` and `Collapsible` accept a `kind` to label their contents and a short `note`. `Section` can also give a `title`.

Give a page `count` as a number from 0 to 9,999 or as `{"bind":"problem_count"}`. The bound value comes from the first popup panel. It can be written by a tool.

A `Button` or `IconButton` inside a page or a panel the page references may have `"open":{"page":"conv","chosen":"line-12"}` in place of `run` and `args`. The popup opens that page and reveals the first matching graph node or tree item; leave `chosen` out to open the page alone (from sockets 12). A tool's answer can give `page` and `chosen` together, and the assistant can pass both to `open_plugin_page`.

## Spacing steps

`0`, `0.5`, `1`, `1.5`, `2`, `3`, `4`, `5`, `6`, `8`, `10`

## Icons

`home`, `play`, `stop`, `restart`, `plus`, `pin`, `keep`, `minus`, `back`, `chevronDown`, `chevronRight`, `chevronLeft`, `chevronsLeft`, `chevronsRight`, `send`, `copy`, `check`, `close`, `trash`, `undo`, `redo`, `pencil`, `download`, `keyboard`, `tune`, `camera`, `window`, `arrowDown`, `arrowUp`, `openUp`, `warning`, `spark`, `sparkles`, `folder`, `folderOpen`, `cube`, `image`, `film`, `clapper`, `particles`, `code`, `file`, `fileCode`, `gamepad`, `brain`, `list`, `history`, `changes`, `eye`, `expand`, `collapse`, `more`, `sidebar`, `pane`, `compose`, `search`, `grid`, `apps`, `gear`, `chat`, `axes`, `pointer`, `box`, `bone`, `person`, `user`, `account`, `sun`, `moon`, `layout`, `sphere`, `wire`, `info`, `layers`, `pause`, `stepBack`, `stepOn`, `loop`, `spin`, `focus`, `eyeOff`, `help`, `flat`, `engine`, `store`, `star`, `starFill`, `heart`, `heartFill`, `users`, `upload`, `server`, `shield`, `bag`, `external`, `trophy`, `frame`, `proven`, `report`, `alert`, `done`, `globe`, `gitBranch`, `bolt`, `columns`, `route`, `skipBack`, `skipOn`, `maximize`, `coin`, `chart`, `screens`, `bell`, `thumbsUp`, `thumbsDown`, `at`, `attach`, `library`, `book`, `map`, `tree`, `flag`, `footsteps`, `music`, `sound`, `waveform`, `building`, `car`, `cloud`, `rain`, `flame`, `gauge`, `leaf`, `mountain`, `palette`, `brush`, `paw`, `phone`, `dashed`, `umbrella`, `wand`, `waves`, `aperture`, `arrowLeft`, `arrowUpRight`, `ban`, `bookOpen`, `circleCheck`, `compass`, `shieldCheck`, `plug`, `blocks`, `swords`

## Popup navigation

Set `needs.sockets` to 6 or later for custom navigation, nested pages, or split panes. Put `nav` beside `pages` in the first popup panel's ui file. The Studio draws three layouts.

- `sidebar`. Pages and groups at the left, folding to icons in a narrow window.
- `rail`. An icon rail at the left at every width.
- `top`. Tabs and group menus at the top, with More when space runs out.

Put `children` on a page to nest its subpages one level deep. They take the same fields as a page, inherit its group and count toward the popup's page limit. With the sidebar folded or the rail shown, a child's tip names both pages. The assistant can open a child with `open_plugin_page` and its id.

From sockets 12, each page has its own share of the settings views, charts and `each`s a panel may hold. Before it they are counted over the whole popup.

For a layout of your own, use a page of Astryx parts, such as TabList, Stack and Section.

## Split panes

Inside a popup page's `ui`, a split uses Astryx `LayoutPanel` and `ResizeHandle` to place two or three panes. The Studio draws the handles between them.

Give `split` a unique id and `direction` as `across` (the default) or `down`. The `panels` list gives each pane a `label`, a `min` and `start` in pixels from 64 to 1200, and its own `ui` list of parts or stages. `start` is at least `min`.

The split stacks below 560 pixels of available width or when the panes can't all fit at their minima. Drag a handle or move it 16 pixels with an arrow key. The Studio keeps the person's split for this plugin on this computer.

```json panel-part
{ "split": "list_and_detail", "panels": [
  { "label": "List", "min": 160, "start": 240, "ui": [{ "astryx": "Text", "children": "Rivers" }] },
  { "label": "Detail", "min": 240, "start": 440, "ui": [{ "astryx": "Text", "children": "Selected river" }] }
] }
```

## What a panel can't use

These Astryx exports are refused, each with what to use instead:

- `BottomSheet`, `BottomSheetSwitcher`, `CommandPalette`, `CommandPaletteEmpty`, `CommandPaletteFooter`, `CommandPaletteGroup`, `CommandPaletteInput`, `CommandPaletteItem`, `CommandPaletteList`, `Overlay`: it covers a whole window, where it could pass for the Studio's own card or its own commands. Use Dialog, Popover or Lightbox, which stay inside the plugin's own place, and a Typeahead for a list to search.
- `DialogHeader`: it is the head the Studio draws on a Dialog, with the plugin's name on it. Give the Dialog its `title` and `description`.
- `AppShell`, `AppShellMobileContext`, `Layout`, `LayoutContent`, `LayoutFooter`, `LayoutHeader`, `MobileNav`, `MobileNavToggle`, `NavHeadingMenu`, `NavHeadingMenuItem`, `NavIcon`, `SideNav`, `SideNavCollapseButton`, `SideNavHeading`, `SideNavItem`, `SideNavSection`, `TopNav`, `TopNavHeading`, `TopNavItem`, `TopNavMegaMenu`, `TopNavMegaMenuFeaturedCard`, `TopNavMegaMenuItem`, `TopNavMenu`, `Outline`: it lays out a whole app or page; the Studio lays out the popup and its parts. Use Stack, Grid, Section, TabList or Toolbar.
- `LayoutPanel`, `ResizeHandle`: it goes inside a Split in a popup page. Give the split its panes and the Studio draws the handles between them.
- `BreadcrumbMenuCheckboxItem`, `BreadcrumbMenuDivider`, `BreadcrumbMenuGroup`, `BreadcrumbMenuItem`, `BreadcrumbMenuRadioGroup`, `BreadcrumbMenuRadioItem`, `BreadcrumbMenuSubMenu`, `ContextMenuCheckboxItem`, `ContextMenuDivider`, `ContextMenuGroup`, `ContextMenuItem`, `ContextMenuRadioGroup`, `ContextMenuRadioItem`, `ContextMenuSubMenu`, `DropdownMenuCheckboxItem`, `DropdownMenuDivider`, `DropdownMenuGroup`, `DropdownMenuItem`, `DropdownMenuRadioGroup`, `DropdownMenuRadioItem`, `DropdownMenuSubMenu`: it is a piece of a menu the Studio builds from its `items`. Give ContextMenu, DropdownMenu or MoreMenu its `items`.
- `BaseTypeahead`, `PowerSearchFilterEditor`, `PowerSearchToken`, `TypeaheadItem`: it is a piece of a search the Studio draws itself: a Typeahead, Tokenizer or ComplexSelector its rows from `options` or `search`, and a PowerSearch its filters from `fields`.
- `LinkProvider`: it changes how links open, which the Studio decides. Give a Link or a Citation its `open`.
- `CheckIndicator`, `CheckboxIndicator`, `RadioIndicator`, `InputClearButton`, `Field`, `FieldLabel`, `FieldStatus`, `TableBody`, `TableCell`, `TableFooter`, `TableHeader`, `TableHeaderCell`, `TableRow`, `TableSelectionToolbar`, `TabMenu`, `OverflowList`, `SelectorOption`: it is a piece the Studio's parts draw themselves: an input brings its own label and status, a Table its rows from `columns` and `data`, and a Selector its choices from `options`.

Any other Astryx name is refused, and the Studio says why.
