# sanity-key-value-input

[![npm version](https://img.shields.io/npm/v/@overpunch/sanity-key-value-input.svg)](https://www.npmjs.com/package/@overpunch/sanity-key-value-input)
[![license: MIT](https://img.shields.io/npm/l/@overpunch/sanity-key-value-input.svg)](#license)
[![sanity: v6 – v7](https://img.shields.io/badge/sanity-v6%20%E2%80%93%20v7-f03e2f.svg)](#requirements)

Sanity Studio input component for editing ordered key-value string pairs. Supports add, remove, and reorder operations with real-time patch updates.

Use it in place of Sanity's default array-of-objects editor when you want a compact, spreadsheet-style row layout — both fields visible inline, with explicit up/down reordering — for metadata, attributes, or any ordered list of `key` → `value` strings.

## Preview

**Empty / initial state** — a single placeholder row with the Add Row button below.

![Empty initial state: one Key/Value row above a full-width Add Row button](https://raw.githubusercontent.com/over-punch/sanity-key-value-input/main/screenshots/empty.png?v=1)

**With entries** — once rows exist, the reorder rail appears on the left and a trash icon on the right of each row.

![Populated state: a filled Engineer/Name row with up/down reorder arrows on the left rail and a trash icon on the right](https://raw.githubusercontent.com/over-punch/sanity-key-value-input/main/screenshots/new-entry.png?v=1)

## Install

```bash
npm install @overpunch/sanity-key-value-input
```

## Usage

Use `KeyValueInput` as a custom `input` component on an array field. The array items must be `object`s with two `string` fields named exactly **`key`** and **`value`** — the component reads and writes those field names directly.

```typescript
import { defineType, defineField } from 'sanity'
import { KeyValueInput } from '@overpunch/sanity-key-value-input'

export const mySchema = defineType({
	name: 'myDocument',
	type: 'document',
	fields: [
		defineField({
			name: 'metadata',
			title: 'Metadata',
			type: 'array',
			of: [
				{
					type: 'object',
					fields: [
						{ name: 'key', type: 'string' },
						{ name: 'value', type: 'string' },
					],
				},
			],
			components: {
				input: KeyValueInput,
			},
		}),
	],
})
```

The component provides:
- Add new key-value pairs
- Remove existing pairs
- Reorder pairs up and down
- Inline editing of both key and value fields

## Data shape & querying

Each row is persisted as an object with an auto-generated `_key` plus the `key` and `value` strings. The component manages `_key` for you (you do not need to set it), so the stored field is an ordered array of:

```mermaid
flowchart LR
	A["metadata (array)"] --> B["{ _key, key, value }"]
	A --> C["{ _key, key, value }"]
	A --> D["…"]
	subgraph item["one row"]
		B1["_key: string  (auto-generated)"]
		B2["key: string   (your label)"]
		B3["value: string (your value)"]
	end
	B -.-> item
```

A stored document field looks like:

```json
"metadata": [
	{ "_key": "a1b2c3d4e", "key": "Engineer", "value": "Name" },
	{ "_key": "f5g6h7i8j", "key": "Edition",  "value": "2024" }
]
```

Read the pairs back with GROQ — array order is preserved:

```groq
*[_type == "myDocument"]{
	"metadata": metadata[]{ key, value }
}
```

## Styling (optional)

The reorder and remove controls render as functional buttons out of the box. For finer visual control they expose styling hooks via the class names `manualButton`, `manualButtonUp`, `manualButtonDown`, and `manualButtonWrap`. The package does not ship CSS for these — add your own rules in the consuming Studio if you want to customise their appearance. Reorder and remove work whether or not you style them.

## Requirements

Supports **Sanity Studio v6 (6.27 or later) and v7** from a single build, on Node.js 22.12 or later. It uses `set()` patches and the array field `components.input` API, and must render inside a Sanity Studio React tree.

The peer dependencies below must be present in the consuming Studio — they already are in any Studio install.

| Package | Supported range |
|---|---|
| `sanity` | `^6.27.0 \|\| ^7.0.0` (Studio v6.27+ and v7) |
| `react` | `^19.2.2` |

`@sanity/ui` and `@sanity/icons` are regular dependencies at `^4.4.16` and `^5.4.1`, installed for you. Those are the majors Studio v6.27+ and v7 ship, so they dedupe with the Studio's own copies.

### Why `@sanity/ui` and `@sanity/icons` go through a compat layer

- **`@sanity/ui` v4 moved components to subpath entries.** `Tooltip`, `Menu`, `MenuButton`, `MenuItem`, `Code`, `Popover`, `Autocomplete`, `Toast` and `useToast` are no longer on the package root.
- **`@sanity/icons` v5 removed every named `*Icon` export** — including `AddIcon`, `ArrowUpIcon`, `ArrowDownIcon` and `TrashIcon`, which this component's controls use.
- **Both still *declare* the removed names in their `.d.ts`, typed `never`.** A named import therefore type-checks, compiles, and only then fails at runtime — the breakage is invisible to `tsc` and to a green build.
- **So this package imports no `@sanity/ui` or `@sanity/icons` symbol directly.** Everything routes through [`@overpunch/sanity-ui-compat`](https://www.npmjs.com/package/@overpunch/sanity-ui-compat) (a real runtime dependency, installed for you), which resolves the installed namespace at runtime and works against either layout.

### Verification status

v6 and v7 support is established by the declared peer ranges, green builds, and the runtime-resolving compat layer. Beyond that, this component has been exercised in **three in-house Studios**. It has **not** been broadly tested in a running Sanity 6 or 7 Studio outside those. Please [open an issue](https://github.com/over-punch/sanity-key-value-input/issues) if you hit a version-specific problem.

### Packaging

- Ships **ESM only** (`dist/index.js`).
- The build sets `dts: false`, so **no bundled `.d.ts` type declarations are shipped.** TypeScript consumers will need their own module declaration, or can import from the published `src/` (exposed via the `source` export condition).

## License

[MIT](https://opensource.org/licenses/MIT) © Liiift Studio
