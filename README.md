# 📍 FiveM Coords Converter

Paste a GTA V / FiveM coordinate in almost any format and get clean Lua back — vector3, vector4, and a Lua table.

## What it does

FiveM development means copying coordinates out of one tool and pasting
them into code in another format: a dev tool prints
`-269.41, -955.72, 31.22`, your config wants
`vector3(-269.41, -955.72, 31.22)`, and a table somewhere else wants
`{ x = -269.41, y = -955.72, z = 31.22 }`. Doing that by hand is slow and
error-prone — one transposed digit teleports your blip across the map.

This converter takes a coordinate in whatever format you already have it
and produces all three Lua forms at once, each with its own Copy button.
It understands the formats FiveM tools actually emit, including a
heading: a fourth number in the input becomes the `w` component of the
vector4, or you can supply the heading in its own field.

## Features

- **Accepts all the common formats:**
  - `x, y, z` — comma-separated
  - `x y z` — space-separated
  - `vector3(x, y, z)`
  - `vector4(x, y, z, heading)`
  - `{x = ..., y = ..., z = ...}` — keyed Lua table (also reads `h`,
    `heading`, or `w` keys for the heading)
- **Three outputs at once, each with a Copy button:**
  - `vector3(...)`
  - `vector4(...)` — uses the heading from the input if present, then the
    Heading field, then `0`
  - `{ x = ..., y = ..., z = ... }` — a Lua table
- **Optional rounding to 4 decimal places** (on by default) so pasted
  output is tidy instead of carrying twelve-digit float tails.
- **Live conversion** — outputs update as you type, paste, or change the
  heading; Enter also triggers it.
- **Clear error message** when the input does not contain three numbers,
  instead of silent garbage.
- Careful parsing: the literal text `vector3` / `vector4` is stripped
  before number extraction, so the `3` in `vector3` is never mistaken for
  a coordinate.

## How to use

1. Paste your coordinate into the **Coordinate input** field, in whatever
   format you have it.
2. If you need a vector4 and your input has no heading, type one into
   the **Heading** field. (If the input already has a fourth number, that
   wins.)
3. Leave **Round to 4 decimals** ticked for clean output, or untick it to
   keep full precision.
4. Click **Copy** next to the format you need — `vector3`, `vector4`, or
   the Lua `table` — and paste it into your resource.

## Example

Input, copied straight from a coordinate tool:

```
-269.41, -955.72, 31.22
```

Outputs:

```lua
vector3(-269.41, -955.72, 31.22)
vector4(-269.41, -955.72, 31.22, 0)
{ x = -269.41, y = -955.72, z = 31.22 }
```

The same position pasted as `vector3(-269.41, -955.72, 31.22)` gives
identical output — and if you add a heading of `221.5` (in the Heading
field, or as a fourth number), the vector4 line becomes:

```lua
vector4(-269.41, -955.72, 31.22, 221.5)
```

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device**.

**Live demo:** https://sensicode99.github.io/fivem-coords/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers. Parsing is a small
hand-written routine: keyed (`x = ...`) input is matched by key, and all
other formats are reduced to their number sequence after the `vector3` /
`vector4` keywords are removed.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
