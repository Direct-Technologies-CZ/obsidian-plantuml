# PlantUML engine (Fidoo build)

These files come from https://plantuml.github.io/plantuml/js-plantuml/ (PlantUML master, 1.2026.11beta1, built 2026-12-15, fetched 2026-12-16).

| File | Content |
|---|---|
| `plantuml.js` | The engine. |
| `sprites.js` | Built-in icons, for example the ArchiMate icons. |
| `archimate.min.js` | The ArchiMate standard library (MIT, plantuml-stdlib/Archimate-PlantUML 3.2.2). |
| `themes.js`, `openiconic.js` | Themes and OpenIconic icons. |

Licence: this build of the engine is GPL-3.0-or-later. The `main.js` of a release built from this branch contains it, so that `main.js` is distributed under GPL-3.0-or-later. Source: https://github.com/plantuml/plantuml

Replace these files with the npm package `@plantuml/core` when a release after 1.2026.10 has the ArchiMate icons (`sprites.js`).
