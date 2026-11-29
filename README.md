# Core VsCode theme

## NOT a Christmas tree

Core includes four dark variants: **Core-Codex**, Core-grinch, Core-dusty and
Core-moonlight.

## Install

Install or update [Core by TiberiuMunteanu](https://marketplace.visualstudio.com/items?itemName=tiberiu-munteanu.core)
from the VS Code Marketplace. The extension ID is `tiberiu-munteanu.core`.
Select **Core-Codex** with **Preferences: Color Theme** (available in version
0.0.2 and later).

For manual installation, download the `.vsix` from the
[latest GitHub release](https://github.com/tibimunteanu/core/releases/latest),
then run **Extensions: Install from VSIX...** in VS Code.

## Core-Codex

Core-Codex uses the exact ChatGPT dark snippet keyword, function and literal
colors. ChatGPT's yellow field color is assigned to Core's **Type** category;
fields and properties use the neutral **Variable** color instead.

Core's categorization is preserved: strings, numbers and booleans share the
orange **Literal** color. Built-in functions use a darker mauve related to ordinary functions. Namespaces
share the yellow Type color, and enum members share the orange Literal color.
Parameters use a muted sage green that complements the mauve functions.

| Core category | Color |
| --- | --- |
| Keyword | `#f8a6c8` |
| Preprocessor | `#df70df` |
| Namespace | `#f9dc78` |
| Type | `#f9dc78` |
| Struct (existing C# struct/enum category) | `#36c7a1` |
| Function | `#b897f4` |
| Variable / field / property | `#e2e4df` |
| Enum member | `#f1a275` |
| Literal | `#f1a275` |
| Comment | `#858785` |
| Punctuation | `#b3b5b3` |
| Parameter | `#b3c98a` |
| Error | `#ff6d76` |
| Static / Zig built-in | `#9678c4` |

The background is `#282928`. Zig primitive types have syntax-only fallbacks;
custom type names require ZLS semantic highlighting. Enable semantic highlighting
and the Zig language extension for the full categorization. Language-specific
overrides from the original Core categories remain in place.

## Generate

Edit the palette and scope mappings in `src/index.ts`, then regenerate the themes:

```sh
npm ci
npm run generate
npx tsc --noEmit
```

Commit the generated theme JSON alongside the generator changes.
