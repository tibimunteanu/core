# Core VsCode theme

## NOT a Christmas tree

Core includes five dark variants: **Core-Codex**, **Core-Codez**, Core-grinch, Core-dusty and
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

Core-Codex uses a ChatGPT-inspired palette with pink keywords and orange literals.
Types and namespaces use sage green; functions use yellow and built-in functions
use the same gray as comments. Parameters use a near-white mauve. Fields and
properties retain the neutral **Variable** color.

Core's categorization is preserved: strings, numbers and booleans share the
orange **Literal** color, as do enum members.

| Core category | Color |
| --- | --- |
| Keyword | `#f8a6c8` |
| Preprocessor | `#df70df` |
| Namespace | `#b3c98a` |
| Type | `#b3c98a` |
| Struct (existing C# struct/enum category) | `#36c7a1` |
| Function | `#f9dc78` |
| Variable / field / property | `#e2e4df` |
| Enum member | `#f1a275` |
| Literal | `#f1a275` |
| Comment | `#858785` |
| Punctuation | `#b3b5b3` |
| Parameter | `#e6ddf5` |
| Error | `#ff6d76` |
| Static / Zig built-in | `#858785` |

The background is `#282928`. Zig primitive types have syntax-only fallbacks;
custom type names require ZLS semantic highlighting. Enable semantic highlighting
and the Zig language extension for the full categorization. Language-specific
overrides from the original Core categories remain in place.

## Core-Codez

Available in version 0.0.6 and later. Select **Core-Codez** with
**Preferences: Color Theme**.

Core-Codez inherits Core-Codex's palette and syntax mappings, with gray normal
text, variables, fields and properties (`#858785`), and soft-white parameters
and comments (`#e2e4df`). Built-ins retain their gray color.

## Generate

Edit the palette and scope mappings in `src/index.ts`, then regenerate the themes:

```sh
npm ci
npm run generate
npx tsc --noEmit
```

Commit the generated theme JSON alongside the generator changes.
