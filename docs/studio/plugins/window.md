---
title: "A plugin's own window"
description: "A plugin can have a window of its own over the Studio, which the Studio draws and the plugin fills with a JSON file."
part: "plugins"
slug: "plugins/window"
order: 68
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# A plugin's own window

A plugin can have a window of its own over the Studio, which the Studio draws and the plugin fills with a JSON file. This is the page to read first when you write one. It covers the pages, every part with its settings, live values from the game, what a button does and where the docs go.

A plugin can have a window of its own over the Studio, which the person opens from the Plugins button. The Studio draws the window: its frame, the head with the plugin's name, maker and version, and the list of pages. The plugin fills the pages with a JSON file, and this page is everything that file may say. Nothing in it is code, a stylesheet or a web address.

The window fills the Studio's own window less a small edge, so a page is about 1,000 pixels wide on a laptop and far narrower in a small window. Under 1088 pixels the list of pages folds to icons. Lay a page out so it reads at both sizes: let rows wrap, and put side-by-side panes in a `split`, which stacks by itself.

## The two files

In cashel-plugin.json, a panel on the `popup` socket names the layout file, and `needs.sockets` says how new a Studio it needs (each part and feature below says its number). The tools it reads and runs are parts beside it:

```json cashel-plugin.json
{ "id": "acme.lamplighter", "name": "Lamplighter", "version": "1.0.0",
  "maker": "Acme", "licence": "MIT", "description": "Lights the lamps of a scene.",
  "needs": { "studio_tools": 1, "sockets": 12, "script_api": 1 },
  "reaches": { "reads_game": "Counts the lamps", "changes_game": "Lights them" },
  "studio_parts": [
    { "kind": "panel", "id": "window", "socket": "popup", "label": "Lamplighter",
      "ui": "studio/window.json" },
    { "kind": "tool", "id": "count_lamps", "code": "studio/count_lamps.luau",
      "description": "Counts the lamps in the scene.", "input": "studio/count_lamps.schema.json" },
    { "kind": "tool", "id": "light_lamps", "code": "studio/light_lamps.luau",
      "description": "Lights one lamp, or every one.", "input": "studio/light_lamps.schema.json" }
  ] }
```

The layout file, whole:

```json panel
{ "theme": "studio", "nav": "sidebar", "reads": ["count_lamps"],
  "pages": [
    { "id": "lamps", "title": "Lamps", "icon": "sun", "group": "Scene", "ui": [
      { "astryx": "Section", "props": { "title": "Lamps in this scene", "padding": 4 }, "children": [
        { "astryx": "Text", "bind": { "children": "read.count_lamps.said" } },
        { "astryx": "Slider", "key": "glow", "default": 60,
          "props": { "label": "Glow", "min": 0, "max": 100 } },
        { "astryx": "HStack", "props": { "gap": 2 }, "children": [
          { "astryx": "Button", "run": "light_lamps",
            "props": { "label": "Light them all", "variant": "primary" } },
          { "astryx": "IconButton", "refresh": true, "props": { "label": "Count again", "icon": "restart" } }
        ] },
        { "astryx": "Banner", "when": { "key": "answer.light_lamps.said" },
          "props": { "status": "success", "title": "Done" },
          "bind": { "description": "answer.light_lamps.said" } }
      ] }
    ] },
    { "id": "list", "title": "Every lamp", "icon": "list", "group": "Scene", "ui": [
      { "astryx": "List", "children": [
        { "astryx": "ListItem", "each": "read.count_lamps.lamps", "bind": { "label": "item.name" },
          "slots": { "endContent": [
            { "astryx": "Button", "run": "light_lamps", "args": { "object": { "bind": "item.id" } },
              "props": { "label": "Light it" } }
          ] } }
      ] },
      { "astryx": "EmptyState", "when": { "key": "read.count_lamps.none" },
        "props": { "title": "No lamps yet" } }
    ] },
    { "id": "about", "title": "About", "icon": "info", "ui": [
      { "astryx": "Text", "children": "Lamplighter lights the lamps of one scene at a time." },
      { "astryx": "Link", "children": "See every lamp", "open": { "page": "list" } }
    ] }
  ] }
```

- `theme`: `studio`, `stone`, `neutral`, `butter`, `chocolate`, `gothic`, `matcha`. `studio` follows the Studio's own look.
- `mode`: `studio`, `light`, `dark`.
- `reads`: the tools whose answers the layout shows (Live values, below).
- `pages`, or `ui` for a window with one page.
- `nav`: how the pages are listed: `sidebar`, `rail`, `top`.

## Pages

Sockets 4. At most 12 pages in at most 3 groups. A page takes:

- `id`: its own word, which `open` and a tool's answer name.
- `title`: at most 40 characters, and `icon`: one of the icons below.
- `group`: the heading it is listed under, at most 24 characters.
- `ui`: its parts, or `panels`: up to 8 of the plugin's other `popup` panels, by id.
- `children`: pages listed under it, one level deep (sockets 6).
- `count`: a pill beside its title, a number or `{ "bind": "<key>" }` (sockets 7).

Only the open page runs. The Studio remembers the last page open for each game. A tool opens a page by answering `{ "page": "<id>", "chosen": "<item>" }`.

## What goes on a page

Each item of a `ui` list, and of a part's `children`, is one of:

- `{ "astryx": "<part>", ... }`: a part, listed below.
- `{ "text": "..." }`: words.
- `{ "stage": "<panel id>", "height": 320 }`: one of the plugin's `stage` panels, the Studio's own viewer on the game, up to 1200 pixels high.
- `{ "split", "direction", "panels" }`: two or three panes the person resizes, each `{ "label", "min", "start", "ui" }`, `direction` `across`, `down` and sizes from 64 to 1200 pixels. It stacks under 560 pixels. Sockets 6.
- `{ "field", "when" }`: a control Astryx has no part for: `vector`, `range`, `curve`, `gradient`, `flags`, `list`, `object` or `asset`. Sockets 10.
- `{ "settings", "only", "when" }`: the Studio's own settings of an object in the scene, the chosen one or `{ "key": "<key>" }`. Sockets 10.
- `{ "board": "<key>", "groups": [...], "cards": [...] }`: the Style editor's canvas for the plugin's own cards, up to 500. Sockets 3, and 12 for a card's `look`, `size` and `body`.
- `{ "draw": { "w", "h", "steps" }, "height": 240 }`: a drawing given as steps. Sockets 12.

ASTRYX-KIT.md shows a split, a field, a settings view, a board and a drawing written out. A layout holds at most 400 items, nested at most 16 deep.

A part takes these keys and no others:

- `astryx`: the part's name.
- `props`: its settings.
- `children`: what it holds: a list of items, or words for a part that holds words.
- `slots`: for a part with slots, each slot's list of items.
- `key`: for a part the person sets, the name its value is kept under for the game. The plugin's tools get it by that name.
- `default`: where that value starts.
- `bind`: `{ "<setting>": "<key or path>" }` fills a setting from a value, and `{ "children": ... }` its words.
- `when`: `{ "key": ... }` shows the part while the value is true or not empty, and `is` or `not` beside it while it is or isn't one thing.
- `each`: a list to draw the part once for each item of.
- `run`: the tool a press runs.
- `args`: that tool's input, on top of the panel's values.
- `open`: what a press opens instead.
- `refresh`: `true` on a Button or an IconButton has the tools in `reads` run again.
- `search`: the tool that finds rows as the person types.
- `clock`: `{ "of": "<key>" }` plays a stage, a sound, a picture's frames or a line chart along with the Clock of that `key`.
- `importer`: the importer a picked file goes to.
- `tools`: buttons, switches, sliders and readings of the plugin's own on a Chart, a Clock, a Compare, a PictureView, a SoundView or a Table.

## Every part

Each line gives what the part is for, what it holds, what it keeps under its `key` when the person sets it, and every setting its `props` take, with `*` on one it needs. "Sockets" is the least `needs.sockets` for it, and 3 is enough for a part that names none. In the settings, `step` is a spacing step, `icon` an icon's name, `size` a number of pixels or words such as `50%`, and words with `|` between them are the only ones allowed. ASTRYX-KIT.md has the shape of `options`, `columns`, `tree`, `menu` and the other lists, under the part's own name.

- **Calendar**: Chooses a day on a calendar. Keeps a date.
- **DateInput**: Chooses a calendar day in a field. Keeps a date. `label*: words; description: words; hasClear: true or false; isDisabled: true or false; presentation: popover | bottom-sheet | native | adaptive-bottom-sheet | adaptive-native`
- **DateRangeInput**: Chooses the first and last day of a date interval. Keeps two dates. `label*: words; description: words; hasClear: true or false; isDisabled: true or false`
- **DateTimeInput**: Chooses a local date and time. Keeps a date and time. `label*: words; description: words; hasClear: true or false; isDisabled: true or false; hasSeconds: true or false`
- **TimeInput**: Chooses a local clock time. Keeps a time. `label*: words; description: words; hasClear: true or false; isDisabled: true or false; hasSeconds: true or false`
- **Timer**: Shows elapsed time from an instant or from when it opens. `start: instant; format: elapsed | clock`
- **Timestamp**: Shows an instant, or the Studio clock when no value is set. `value: instant; format: system_date | system_time | system_date_time | relative`
- **CodeBlock**: Shows code as read-only text in the Studio's syntax colours. `code*: words; language: text | typescript | javascript | tsx | jsx | json | html | xml | svg | css | scss | less | python | php | hack | bash | shell | yaml | markdown; title: words; hasLanguageLabel: true or false; hasLineNumbers: true or false; isWrapped: true or false`
- **AlertDialog**: A button that asks the person to be sure, inside the plugin's own place, before it runs one of the plugin's tools. The Studio writes the plugin's name on it. A run that needs the person's yes still asks with the Studio's own question. Takes `run`. Sockets 9. `button*: button; title*: words; description: words; actionLabel*: words; cancelLabel: words; actionVariant: primary | destructive`
- **AspectRatio**: Holds what is inside to a shape, such as 16 by 9. Holds parts. `ratio*: number; shape: rectangle | ellipse; fit: cover | contain | center`
- **Avatar**: A person's or thing's initials in a circle. It shows no picture. `name*: words; size: xsm | sm | md | lg | xl; shape: circle | rounded | square; tooltip: words`
- **AvatarGroup**: Avatars in an overlapping row. Holds Avatar, AvatarGroupOverflow. `size: xsm | sm | md | lg | xl; shape: circle | rounded | square`
- **AvatarGroupOverflow**: The +N at the end of an avatar group. Goes in AvatarGroup. `count*: 0 to 9999`
- **AvatarStatusDot**: A small dot saying how someone is. `variant: success | neutral | error; label: words`
- **Badge**: A small coloured label. `label*: words; variant: neutral | info | success | warning | error | blue | cyan | green | orange | pink | purple | red | teal | yellow; icon: icon`
- **Banner**: A message across the panel: information, a warning, an error or a success. Holds parts. Slots: `endContent`. `status*: info | warning | error | success; title*: words; description: words; icon: icon; container: card | section; elevation: none | low | med | high; collapsible: true or false`
- **Blockquote**: Quoted words. Holds words. `cite: words`
- **BreadcrumbItem**: One step of a breadcrumb trail. Holds words. Goes in Breadcrumbs. `isCurrent: true or false; startIcon: icon`
- **Breadcrumbs**: Where the person is, as a trail of steps. Holds BreadcrumbItem. `label: words; variant: default | supporting`
- **Button**: A button that runs one of the plugin's tools. Takes `run` or `open`. `label*: words; variant: primary | secondary | ghost | destructive; size: sm | md | lg; elevation: none | low | med | high; icon: icon; isIconOnly: true or false; isDisabled: true or false; isLoading: true or false; width: size; tooltip: words`
- **ButtonGroup**: Buttons joined in a row or a column. Holds Button, IconButton, ToggleButton, MoreMenu, DropdownMenu. `label*: words; orientation: horizontal | vertical; size: sm | md | lg; elevation: none | low | med | high; isDisabled: true or false`
- **Card**: A box with an edge and a background. Holds parts. `variant: default | transparent | muted | blue | cyan | gray | green | orange | pink | purple | red | teal | yellow; elevation: none | low | med | high; padding: step; width: size; height: size; maxWidth: size; minHeight: size`
- **Carousel**: A row that scrolls sideways, one card at a time. Holds parts. `label: words; gap: step; padding: step; hasButtons: true or false; hasEdgeFade: true or false; hasLoop: true or false; hasSnap: true or false`
- **Center**: Puts what is inside in the middle. Holds parts. `axis: both | horizontal | vertical; width: size; height: size; maxWidth: size; minHeight: size; padding: step; isInline: true or false`
- **Chart**: Rows of numbers as lines, areas, bars, shares of a whole, points, a radar, a heat map or a histogram, in the Studio's colours, with each number on hover and as a table. Keeps the rows picked, by `id`. Takes `open`. Sockets 10. `kind*: line | area | bar | share | scatter | radar | heat | histogram; label*: words; rows*: rows; x*: words; series: series; y: words; name: words; size: words; bins: 2 to 60; isStacked: true or false; unit: words; min: number; max: number; limit: number; limitLabel: words; xLabel: words; yLabel: words; pickedIn: words; description: words; height: 80 to 600`
- **CheckboxInput**: One box to tick. Keeps true or false. `label*: words; isLabelHidden: true or false; description: words; isDisabled: true or false; size: sm | md`
- **CheckboxList**: A list of boxes to tick; it keeps the ticked items' values as a list. Holds CheckboxListItem. Keeps the ones picked. `label*: words; isLabelHidden: true or false; description: words; density: compact | balanced | spacious; hasDividers: true or false; isDisabled: true or false`
- **CheckboxListItem**: One box of a checkbox list. Goes in CheckboxList. `label*: words; value*: words; description: words; isDisabled: true or false`
- **Citation**: A small numbered mark beside words, naming where they come from; pressing it opens what its `open` names. Takes `open`. Sockets 9. `number*: 1 to 999; title*: words; variant: number | label; icon: icon`
- **ClickableCard**: A card that runs one of the plugin's tools when pressed. Holds parts. Takes `run` or `open`. `label*: words; variant: default | transparent | muted | blue | cyan | gray | green | orange | pink | purple | red | teal | yellow; elevation: none | low | med | high; padding: step; width: size; height: size; isDisabled: true or false`
- **Clock**: Play, a bar to drag, repeat and a speed, for the viewers that read it with `clock` (below): it moves them together. It keeps the second it last stood still at. Keeps a number. Sockets 32. `label*: words; seconds*: number; loop: true or false; fps: number; marks: marks`
- **Code**: Words in the code typeface, inside a line. Holds words. `color: primary | secondary | inherit`
- **Collapsible**: Parts under a heading that folds away. Holds parts. `trigger*: words; defaultIsOpen: true or false; isDisabled: true or false; chevronPosition: start | end; kind: Stage | Controls | Table | Tree | Timeline | Curve | Canvas | Log; note: words`
- **CollapsibleGroup**: Collapsibles together, one or several open at a time. Holds Collapsible. `type: single | multiple; hasDividers: true or false; density: compact | balanced | spacious; chevronPosition: start | end`
- **Colour**: The Studio colour picker, a hex field and optional named swatches. Keeps a colour. `label*: words; isDisabled: true or false; swatches: swatches`
- **Compare**: Two to four rows side by side, which the person chooses: their models at one scale and turned together, their pictures, and the fields listed, with what differs marked. Keeps the rows picked, by `id`. Takes `open`. Sockets 32. `label*: words; rows*: rows; fields*: fields to compare; model: words; picture: words; pickedIn: words; height: 80 to 1200`
- **ComplexSelector**: A button showing what is picked; it opens a list the person searches by typing, each row with its icon and detail. Give its rows as `options`, or name the tool that finds them in `search`. Keeps the row picked. Sockets 9. `label*: words; isLabelHidden: true or false; description: words; options: options; placeholder: words; emptySearchText: words; hasEntriesOnFocus: true or false; maxMenuItems: 1 to 64; hasClear: true or false; size: sm | md | lg; isDisabled: true or false; width: size`
- **ContextMenu**: An area with a menu of its own, opened by a right-click or the keyboard's menu key; each item runs one of the plugin's tools. Holds parts. Sockets 9. `items*: menu; label: words; isDisabled: true or false`
- **Dialog**: A button that opens a card over the plugin's own place, holding any parts. The Studio writes the plugin's name on it, and it never covers the popup's head, the chat or another window. A button in its `footer` closes it when pressed. Holds parts. Slots: `footer`. Sockets 9. `button*: button; title*: words; description: words; width: size`
- **Divider**: A line between parts, with words on it if given. `orientation: horizontal | vertical; label: words; variant: subtle | strong; isFullBleed: true or false`
- **DropdownMenu**: A button that opens a menu; each item runs one of the plugin's tools. `items*: menu; button*: button; hasChevron: true or false`
- **EmptyState**: What a panel shows when it has nothing yet. Slots: `actions`. `title*: words; description: words; icon: icon; headingLevel: 1 to 6; isCompact: true or false`
- **FileInput**: A field that opens the Studio's own file picker and hands the one file picked to the plugin's `importer` it names. It offers the kinds of file the importer's `accepts` lists, and the plugin never sees where the file is. Sockets 9. `label*: words; isLabelHidden: true or false; description: words; placeholder: words; isDisabled: true or false; width: size`
- **FormLayout**: Lays inputs out as a form. Holds parts. `direction: vertical | horizontal | horizontal-labels`
- **Gauge**: One number against its range, with where it stops being fine. Sockets 10. `label*: words; value*: number; min: number; max: number; unit: words; warnFrom: number; badFrom: number; warnLabel: words; badLabel: words; description: words`
- **Grid**: Parts in columns. Holds parts. `columns: count or { minWidth, max }; gap: step; rowGap: step; columnGap: step; rowHeight: 1 to 2000; align: start | center | end | stretch; justify: start | center | end | stretch; width: size; height: size`
- **GridSpan**: One part of a grid that spans more than one column or row. Holds parts. `columns: 1 to 12; rows: 1 to 12`
- **HStack**: Parts in a row. Holds parts. `gap: step; padding: step; hAlign: start | center | end | stretch | between | around | evenly; vAlign: start | center | end | stretch | between | around | evenly; wrap: nowrap | wrap; width: size; height: size`
- **Heading**: A heading. Holds words. `level*: 1 to 6; type: display-1 | display-2 | display-3; weight: normal | medium | semibold | bold; color: primary | secondary | disabled | placeholder | accent | inherit; maxLines: 1 to 20; justify: start | center | end`
- **HoverCard**: Parts with a small card of more about them, shown while the pointer or the keyboard is on them. The card is only to read: nothing on it runs, opens or keeps anything. Holds parts. Slots: `content`. Sockets 9. `placement: above | below | start | end; alignment: start | center | end; width: size`
- **Icon**: One of the Studio's icons. `icon*: icon; color: primary | secondary | tertiary | disabled | accent | success | error | warning | inherit | blue | red | green | gray | cyan | teal | yellow | orange | pink | purple; size: xsm | sm | md | lg; label: words`
- **IconButton**: A button showing only an icon; it runs one of the plugin's tools. Takes `run` or `open`. `icon*: icon; label*: words; variant: primary | secondary | ghost | destructive; size: sm | md | lg; isDisabled: true or false; tooltip: words`
- **InputGroup**: Inputs and words joined in one row. Holds TextInput, NumberInput, Selector, InputGroupText, Button, IconButton. `label*: words; isLabelHidden: true or false; description: words; isDisabled: true or false; size: sm | md | lg`
- **InputGroupText**: Words joined to an input, such as a unit. Holds words. Goes in InputGroup.
- **Item**: A row with a label, words under it and parts at either end; it runs a tool when pressed, if given one. Slots: `startContent`, `endContent`. Takes `run` or `open`. `label*: words; description: words; density: compact | balanced | spacious; align: center | start; isSelected: true or false; isDisabled: true or false`
- **Kbd**: A key or keys to press, such as `mod+S`. `keys*: words`
- **Lightbox**: Pictures the person looks at big, one at a time, over the plugin's own place: from the plugin's folder, or the game's own assets. With a `button` it opens from that; without one it shows its pictures small, and pressing one opens it. Sockets 9. `media*: pictures; button: button; label: words; hasZoom: true or false`
- **Link**: Words that open what their `open` names when pressed: one of the popup's pages, an asset, a scene object or a file in the Studio, or a web site the plugin's `reaches.sites` lists. The Studio shows the person a web address in full and opens it only when they say yes. Holds words. Takes `open`. Sockets 9. `type: body | large | label | supporting | code | display-1 | display-2 | display-3 | inherit; size: 4xs | 3xs | 2xs | xsm | sm | base | lg | xl | 2xl | 3xl | 4xl; weight: normal | medium | semibold | bold; color: primary | secondary | disabled | placeholder | accent | inherit; hasUnderline: true or false; isStandalone: true or false; tooltip: words; isDisabled: true or false`
- **List**: A list of rows. Holds ListItem. Slots: `header`. `density: compact | balanced | spacious; hasDividers: true or false; listStyle: none | disc | decimal | circle`
- **ListItem**: One row of a list; it runs a tool when pressed, if given one. Goes in List. Slots: `startContent`, `endContent`. Takes `run` or `open`. `label*: words; description: words; isDisabled: true or false; isSelected: true or false`
- **Markdown**: Words written in Markdown. Links show as words and pictures are left out; fenced code shows without colours. Holds words. `density: default | compact; headingLevelStart: 1 to 6`
- **MetadataList**: Labels and their values, in columns. Holds MetadataListItem. `columns: multi | single; label: words; orientation: horizontal | vertical; title: words; maxNumOfItems: 1 to 100`
- **MetadataListItem**: One label and its value. Holds parts. Goes in MetadataList. `label*: words; icon: icon`
- **MoreMenu**: A ... button that opens a menu; each item runs one of the plugin's tools. `items*: menu; label: words; variant: primary | secondary | ghost | destructive; size: sm | md | lg; icon: icon; isDisabled: true or false`
- **MultiSelector**: A drop-down list to pick several from; it keeps their values as a list. Keeps the ones picked. `label*: words; isLabelHidden: true or false; description: words; options*: options; placeholder: words; size: sm | md | lg; variant: input | secondary | ghost; hasSelectAll: true or false; hasSearch: true or false; maxBadges: 0 to 64; isDisabled: true or false; width: size`
- **NumberInput**: A number in a box. With a `placeholder` and no `default` it starts empty, and a press leaves it out for the tool to choose. Keeps a number. `label*: words; isLabelHidden: true or false; description: words; min: number; max: number; step: number; units: words; isIntegerOnly: true or false; hasNumberSteppers: true or false; placeholder: words; size: sm | md | lg; isDisabled: true or false; isReadOnly: true or false; width: size`
- **Pagination**: Page numbers; it keeps the page, from 1. It shows numbers, never one dot a page, so a long list stays tidy. Keeps a page number. `totalItems: 0 to 1000000; totalPages: 1 to 100000; pageSize: 1 to 1000; variant: pages | count | compact | input | none; hasFirstLast: true or false; size: sm | md; isDisabled: true or false; label: words`
- **Picture**: A picture as wide as the panel, whole and in its own shape: one from the plugin's folder (`picture`) or one of the game's assets by its id (`asset`), never an address. `alt` says what it shows. Give `height` with `fit` to crop it to a box. With `open`, pressing it opens what that names. Takes `open`. Sockets 19. `picture: picture; asset: asset id; alt*: words; caption: words; width: size; height: size; fit: contain | cover`
- **PictureView**: A picture the person looks into: zoom, move, one channel, what is behind it, three by three to check its edges, its frames, and a second picture wiped against it. The pixel under the pointer is said in words. Sockets 32. `label*: words; picture: picture; asset: asset id; beside: asset id; besideLabel: words; height: 80 to 1200; bar: full | small | none; channel: all | red | green | blue | alpha; background: checks | dark | light; isTiled: true or false; isPixelated: true or false; columns: 1 to 64; rows: 1 to 64; frames: 1 to 4096; fps: 1 to 60`
- **Popover**: A button that opens a small card beside it, holding any parts, inside the plugin's own place. Holds parts. Sockets 9. `button*: button; placement: above | below | start | end; alignment: start | center | end; width: size; label: words`
- **PowerSearch**: A search box that builds filters from the `fields` the file declares; it keeps the filters set as a list. Its tools get them with the panel's values and do the finding. Keeps the filters set. Sockets 9. `label*: words; isLabelHidden: true or false; fields*: fields; placeholder: words; hasClear: true or false; resultCount: number; size: sm | md | lg; isDisabled: true or false`
- **ProgressBar**: How far along something is; `value` can be bound to a value a tool writes. `value: number; max: number; label*: words; isLabelHidden: true or false; hasValueLabel: true or false; variant: accent | success | warning | neutral | error; isIndeterminate: true or false; isDisabled: true or false`
- **RadioList**: Round buttons to pick one from; it keeps the picked item's value. Holds RadioListItem. Keeps the one picked. `label*: words; isLabelHidden: true or false; description: words; orientation: horizontal | vertical; isDisabled: true or false; size: sm | md`
- **RadioListItem**: One round button of a radio list. Goes in RadioList. `label*: words; value*: words; description: words; isDisabled: true or false`
- **ScrollableArea**: An area that scrolls when what is inside is taller or wider. Holds parts. `label*: words; axis: inline | block | both; width: size; height: size; maxWidth: size; minHeight: size; padding: step`
- **Section**: A part of the panel with its own background. Holds parts. `variant: section | transparent | muted; padding: step; dividers: true or false; width: size; height: size; title: words; kind: Stage | Controls | Table | Tree | Timeline | Curve | Canvas | Log; note: words`
- **SegmentedControl**: Joined buttons to pick one from; it keeps the picked item's value. Holds SegmentedControlItem. Keeps the one picked. `label*: words; size: sm | md | lg; layout: hug | fill; isDisabled: true or false`
- **SegmentedControlItem**: One button of a segmented control. Goes in SegmentedControl. `value*: words; label*: words; isLabelHidden: true or false; icon: icon; isDisabled: true or false`
- **SelectableCard**: A card the person picks or unpicks. Holds parts. Keeps true or false. `label*: words; variant: default | transparent | muted | blue | cyan | gray | green | orange | pink | purple | red | teal | yellow; elevation: none | low | med | high; padding: step; width: size; height: size; isDisabled: true or false`
- **Selector**: A drop-down list to pick one from; it keeps the picked option's value. Keeps the one picked. `label*: words; isLabelHidden: true or false; description: words; options*: options; placeholder: words; size: sm | md | lg; variant: input | secondary | ghost; hasSearch: true or false; isDisabled: true or false; width: size`
- **Skeleton**: A grey shape where something is loading. `width: size; height: size; index: 0 to 100`
- **Slider**: A number on a slider. Keeps a number. `label*: words; isLabelHidden: true or false; description: words; min: number; max: number; step: number; orientation: horizontal | vertical; valueDisplay: tooltip | text | none; marks: marks; isDisabled: true or false; width: size`
- **SoundView**: A sound as its wave: play, a bar to drag, repeat and marks. With a `key` the person drags over a part of it. Keeps a part of the sound. Sockets 32. `label*: words; asset*: asset id; height: 48 to 400; bar: full | small | none; loop: true or false; marks: marks; starts: number`
- **Spinner**: A turning circle while something works. `size: sm | md | lg | xl; shade: default | onMedia | subtle | inherit; label: words`
- **Stack**: Parts in a row or a column. Holds parts. `direction: horizontal | vertical; gap: step; padding: step; hAlign: start | center | end | stretch | between | around | evenly; vAlign: start | center | end | stretch | between | around | evenly; wrap: nowrap | wrap; width: size; height: size; isScrollable: true or false`
- **StackItem**: One part of a stack that grows or keeps its size. Holds parts. `size: fill | hug; isScrollable: true or false`
- **StatusDot**: A coloured dot saying how something is. `variant*: success | warning | error | accent | neutral; label*: words; isPulsing: true or false; tooltip: words`
- **Step**: One step of a stepper. Holds parts. Goes in Stepper. `step*: 0 to 100; label*: words; description: words; status: accent | success | warning | error; isDisabled: true or false; isOptional: true or false`
- **Stepper**: Numbered steps, one of them the step now; `activeStep` can be bound to a value a tool writes. Holds Step. `activeStep*: 0 to 100; orientation: horizontal | vertical; label: words; density: compact | balanced | spacious`
- **Switch**: On or off. Keeps true or false. `label*: words; isLabelHidden: true or false; description: words; isDisabled: true or false; size: sm | md; labelPosition: start | end; labelSpacing: hug | spread`
- **Tab**: One tab of a tab list. Goes in TabList. `value*: words; label*: words; isLabelHidden: true or false; icon: icon`
- **TabList**: Tabs to pick one from; it keeps the picked tab's value, which parts' `when` can show by. Holds Tab. Keeps the one picked. `size: sm | md | lg; layout: hug | fill; hasDivider: true or false; isFullBleed: true or false`
- **Table**: Rows under column headings; `data` can be bound to rows a tool writes, or to the plugin's own data assets. Keeps the rows picked, by `id`. Takes `open`. `columns*: columns; data: rows; edits: words; isSortable: true or false; sort: { key, isDescending }; hasSearch: true or false; density: compact | balanced | spacious; dividers: rows | columns | grid | none; isStriped: true or false; hasHover: true or false; verticalAlign: middle | top | bottom; textOverflow: wrap | truncate`
- **Text**: Words. Holds words. `type: body | large | label | supporting | code | display-1 | display-2 | display-3 | inherit; size: 4xs | 3xs | 2xs | xsm | sm | base | lg | xl | 2xl | 3xl | 4xl; color: primary | secondary | disabled | placeholder | accent | inherit; weight: normal | medium | semibold | bold; display: inline | block; maxLines: 1 to 50; justify: start | center | end; textWrap: wrap | nowrap | balance | pretty; hasStrikethrough: true or false; hasTabularNumbers: true or false`
- **TextArea**: Lines of words in a box. Keeps words. `label*: words; isLabelHidden: true or false; description: words; placeholder: words; rows: 1 to 30; maxLength: 1 to 4000; size: sm | md | lg; isDisabled: true or false; isReadOnly: true or false; width: size`
- **TextInput**: Words in a box. Keeps words. `label*: words; isLabelHidden: true or false; description: words; placeholder: words; size: sm | md | lg; isDisabled: true or false; isReadOnly: true or false; hasClear: true or false; startIcon: icon; width: size`
- **Thumbnail**: A small picture: one from the plugin's folder (`picture`) or one of the game's assets by its id (`asset`), never an address. With `open`, pressing it opens what that names. Its `size` is 28 points a side at `xsm`, 40 at `sm`, 56 at `md` and 96 at `lg`, as it is when left out: `xsm` and `sm` suit a list's rows and a heading. Takes `open`. Sockets 9. `picture: picture; asset: asset id; label: words; alt: words; size: xsm | sm | md | lg; isDisabled: true or false`
- **Toast**: A line in the Studio's own notice, with the plugin's name, each time a tool writes new words to the key its `body` is bound to. It draws nothing in the panel. Sockets 9. `body*: words; type: info | error`
- **ToggleButton**: A button that stays pressed or not. In a toggle button group it names the `value` it gives the group, and the group keeps it. Keeps true or false. `label*: words; size: sm | md | lg; elevation: none | low | med | high; icon: icon; pressedIcon: icon; isIconOnly: true or false; isDisabled: true or false; tooltip: words; value: words`
- **ToggleButtonGroup**: Toggle buttons to pick one from (`type` single, the value of the picked one) or several (`type` multiple, a list). Each button names its `value`. Holds ToggleButton. Keeps the one or ones picked. `label*: words; type: single | multiple; orientation: horizontal | vertical; size: sm | md | lg; isDisabled: true or false`
- **Token**: A small chip with a label; it runs a tool when pressed, if given one. Takes `run`. `label*: words; size: sm | md | lg; color: default | red | orange | yellow | green | teal | cyan | blue | purple | pink | gray; icon: icon; isDisabled: true or false; description: words`
- **Tokenizer**: Picks several rows by typing to find each; it keeps them as a list. Give its rows as `options`, or name the tool that finds them in `search`. Keeps the rows picked. Sockets 9. `label*: words; isLabelHidden: true or false; description: words; options: options; placeholder: words; emptySearchText: words; hasEntriesOnFocus: true or false; maxMenuItems: 1 to 64; maxEntries: 1 to 64; hasClear: true or false; size: sm | md | lg; isDisabled: true or false; width: size`
- **Toolbar**: A bar of parts: at its start, its middle and its end. Slots: `startContent`, `centerContent`, `endContent`. `label*: words; size: sm | md | lg; gap: step; orientation: horizontal | vertical; variant: section | transparent | muted; dividers: true or false`
- **Tooltip**: Words that show while the pointer is over what is inside. Holds parts. `content*: words; placement: above | below | start | end`
- **TreeList**: A tree of rows that fold. Give the tree a key to keep a selected row. Keeps the item picked. `items*: tree; density: compact | balanced | spacious; variant: lineGuides | noGuides`
- **Typeahead**: Picks one row by typing to find it. Give its rows as `options`, or name the tool that finds them in `search`. Keeps the row picked. Sockets 9. `label*: words; isLabelHidden: true or false; description: words; options: options; placeholder: words; emptySearchText: words; hasEntriesOnFocus: true or false; maxMenuItems: 1 to 64; hasClear: true or false; size: sm | md | lg; isDisabled: true or false; width: size`
- **VStack**: Parts in a column. Holds parts. `gap: step; padding: step; hAlign: start | center | end | stretch | between | around | evenly; vAlign: start | center | end | stretch | between | around | evenly; width: size; height: size`
- **Video**: A short silent video from the plugin's folder, never an address, playing while it is in sight. `poster` is the still picture shown until it plays, when the computer asks for less motion and when it can't play; `alt` says what it shows. With `loop` it starts again at its end. The person can pause it. Sockets 19. `video*: video; poster*: picture; alt*: words; caption: words; loop: true or false; width: size; height: size; fit: contain | cover`
- **VisuallyHidden**: Words a screen reader reads that don't show. Holds words.

Any other Astryx name is refused, and check_plugin says what to use instead.

Spacing steps: 0, 0.5, 1, 1.5, 2, 3, 4, 5, 6, 8, 10.

Icons: home, play, stop, restart, plus, pin, keep, minus, back, chevronDown, chevronRight, chevronLeft, chevronsLeft, chevronsRight, send, copy, check, close, trash, undo, redo, pencil, download, keyboard, tune, camera, window, arrowDown, arrowUp, openUp, warning, spark, sparkles, folder, folderOpen, cube, image, film, clapper, particles, code, file, fileCode, gamepad, brain, list, history, changes, eye, expand, collapse, more, sidebar, pane, compose, search, grid, apps, gear, chat, axes, pointer, box, bone, person, user, account, sun, moon, layout, sphere, wire, info, layers, pause, stepBack, stepOn, loop, spin, focus, eyeOff, help, flat, engine, store, star, starFill, heart, heartFill, users, upload, server, shield, bag, external, trophy, frame, proven, report, alert, done, globe, gitBranch, bolt, columns, route, skipBack, skipOn, maximize, coin, chart, screens, bell, thumbsUp, thumbsDown, at, attach, library, book, map, tree, flag, footsteps, music, sound, waveform, building, car, cloud, rain, flame, gauge, leaf, mountain, palette, brush, paw, phone, dashed, umbrella, wand, waves, aperture, arrowLeft, arrowUpRight, ban, bookOpen, circleCheck, compass, shieldCheck, plug, blocks, swords.

## Live values

Sockets 11. `bind`, `when`, an arg and the `key` of a thing to `open` take a key of the panel's own values, or a path with a dot in it:

- `read.<tool>.`: the answer of a tool the layout lists under `reads`.
- `answer.<tool>.`: the last answer of a tool a part of this panel ran, or of an automatic job.
- `chosen.`: the object chosen in the scene: `id`, `name`, `kind`, `place`.
- `play.`: the game the person plays, in a panel on the `game.play` socket.
- `data.<kind>`: every asset of one of the plugin's own kinds of data, as rows (below).
- `item.`: one item of the list an `each` goes over.

`reads` lists up to 8 of the plugin's `boxed` tools, by id or as `{ "tool", "args" }`. The Studio runs them when the page opens, after the game, the panel's values or the chosen object change, after a tool the panel ran, and when a part with `"refresh": true` is pressed. A read changes nothing and shares one second with the others. A path goes at most 6 names deep and works nothing out, so have the tool answer the words to show. A name the answer doesn't have shows nothing, and the preview and the panel both say so.

`each` draws its part once for every item of a list, at most 500, with `item.<name>` inside it. At most 8 in a layout, each repeating at most 20 parts, and all of them together at most 6000. For a long list, bind a `Table`'s `data` instead.

## What a press does

- `run` runs a tool with the panel's values, and `args` on top of them. An arg may be `{ "bind": "item.id" }`. What a tool changes in the game is one change, which one Undo takes back.
- `open` moves the person and changes nothing: `{ "page": "<id>", "chosen": "<item>" }`, `{ "asset": "<id>" }`, `{ "object": "<id>" }`, `{ "file": "<id>" }`, `{ "data": "<id>" }`, or `{ "site": "https://..." }`, a whole address on a site `reaches.sites` names, which the person reads and says yes to first. A page's `chosen` can be left out. Sockets 9, and 7 for a page.
- `search` names the `boxed` tool that finds rows as the person types, for Typeahead, Tokenizer and ComplexSelector. It answers at most 64 rows. Sockets 9.
- `importer` names the `boxed` importer a FileInput hands its one file to, at most 4 MB. Sockets 9.

## Pictures

A setting that takes a `picture` takes a file in the plugin's folder, such as `pictures/logo.png` (.png, .jpg, .jpeg, .webp), at most 4 MB and 4096 pixels a side. An `asset id` is one of the game's own assets. Write a picture with write_plugin_file's `base64`, or copy one from the person's Library with `from_library`. No part loads an address.

## Look at it

The files can't say how the window looks. Once check_plugin says ready, call preview_plugin: it draws up to 4 pages a call as the person sees them, filled from a copy of a game you name or from a new one that starts as the plugin's first test does, and presses nothing. Ask for `narrow` and for `light` as well before you finish. It names each of these:

- `problem`: it can't be drawn. Fix the panel's file: the words name the place in it.
- `nothing`: a value it shows wasn't there. Have the tool answer that name, or put the part behind a `when`.
- `picture`: a picture didn't show. Write the file with write_plugin_file, as a PNG, JPEG or WebP at the path the layout names.
- `cut_off`: words are cut off. Use fewer words, or give the part more room.
- `split`: a word is broken in two, as its part is too narrow for it. Give the part more room: a narrower or missing column beside it, or a row that wraps.
- `outside`: a part goes past the edge of the page. Let the row wrap, or give the part a smaller width.
- `contrast`: words are too close in colour to what is behind them. Leave the colour to the Studio, or pick one further from what is behind it.

It can't name everything, so look at each picture as the person would: what they came for should be the first thing they see, and nothing should be crowded or left empty. Then run test_plugin.

## Docs

Give the window no page of docs: write them in the plugin's `docs` folder, where the person and the Studio's assistant read them. `index.md` says what the plugin does and the first steps, `changes.md` what changed in each version, and a file named for a page, such as `lamps.md`, what that page is for. STUDIO-CALLS.md has the examples they may hold.
