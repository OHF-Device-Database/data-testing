## structure

```
├── entities
│   ├── brands
│   │   ├── 41
│   │   │   └── 42
│   │   │       ├── 41423942-68d6-4498-866b-79ea0e174db9
│   │   │       │   └── v1-name.json
│   │   │       └── 41424e61-876b-406b-93e7-476fb00eb747
│   │   │           └── v1-name.json
│   │   └── 52
│   │       └── 2f
│   │           └── 522f6647-40a2-475c-ba32-8c3dd554c0f5
│   │               ├── v1-alias-of.json → entity:brand:41423942-68d6-4498-866b-79ea0e174db9
│   │               └── v1-name.json
│   ├── categories
│   │   ├── air-conditioner
│   │   │   ├── v1-highlights.json
│   │   │   ├── v1-matter-device-types.json
│   │   │   ├── v1-name
│   │   │   │   └── en.json
│   │   │   └── v1-parent.json → entity:category:climate-control
│   │   ├── climate-control
│   │   │   └── v1-name
│   │   │       └── en.json
│   │   ├── entertainment
│   │   │   └── v1-name
│   │   │       └── en.json
│   │   ├── fan
│   │   │   ├── v1-matter-device-types.json
│   │   │   ├── v1-name
│   │   │   │   └── en.json
│   │   │   └── v1-parent.json → entity:category:climate-control
│   │   ├── hvac
│   │   │   ├── v1-matter-device-types.json
│   │   │   ├── v1-name
│   │   │   │   └── en.json
│   │   │   └── v1-parent.json → entity:category:climate-control
│   │   ├── lighting
│   │   │   ├── v1-highlights.json → [trait:device:v1-fitting, trait:device:v1-brightness]
│   │   │   ├── v1-matter-device-types.json
│   │   │   └── v1-name
│   │   │       ├── de.json
│   │   │       └── en.json
│   │   ├── power-and-energy
│   │   │   ├── v1-matter-device-types.json
│   │   │   └── v1-name
│   │   │       └── en.json
│   │   └── tv
│   │       ├── v1-matter-device-types.json
│   │       ├── v1-name
│   │       │   └── en.json
│   │       └── v1-parent.json → entity:category:entertainment
│   └── devices
│       ├── 45
│       │   └── d6
│       │       ├── 45d6565b-b3ee-412d-8e43-f74e34222d50
│       │       │   ├── v1-brand.json → entity:brand:41423942-68d6-4498-866b-79ea0e174db9
│       │       │   ├── v1-categories.json → [entity:category:lighting]
│       │       │   └── v1-name.json
│       │       └── 45d6718c-bb96-4a86-b646-94418980cb88
│       │           ├── v1-brand.json → entity:brand:41423942-68d6-4498-866b-79ea0e174db9
│       │           ├── v1-categories.json → [entity:category:air-conditioner, entity:category:fan]
│       │           ├── v1-name.json
│       │           └── v1-overview
│       │               ├── de.json
│       │               ├── en.json
│       │               └── fr.json
│       └── eb
│           └── 23
│               └── eb23a53a-e447-4f8d-8755-68ab6c6307d2
│                   ├── v1-brand.json → entity:brand:522f6647-40a2-475c-ba32-8c3dd554c0f5
│                   ├── v1-categories.json → [entity:category:climate-control]
│                   ├── v1-duplicate-of.json → entity:device:45d6565b-b3ee-412d-8e43-f74e34222d50
│                   └── v1-name.json
└── traits
    ├── brands
    │   ├── v1-alias-of
    │   │   ├── definition.jsonc
    │   │   └── translations
    │   │       └── en.json
    │   └── v1-name
    │       ├── definition.jsonc
    │       └── translations
    │           ├── de.json
    │           └── en.json
    ├── categories
    │   ├── v1-name
    │   │   ├── definition.jsonc
    │   │   └── translations
    │   │       ├── de.json
    │   │       ├── en.json
    │   │       └── fr.json
    │   ├── v1-matter-device-types
    │   │   ├── definition.jsonc
    │   │   └── translations
    │   │       └── en.json
    │   ├── v1-parent
    │   │   ├── definition.jsonc
    │   │   └── translations
    │   │       └── en.json
    │   ├── v1-wants
    │   │   ├── definition.jsonc
    │   │   └── translations
    │   │       └── en.json
    │   └── v1-highlights
    │       ├── definition.jsonc
    │       └── translations
    │           ├── en.json
    │           └── nl.json
    └── devices
        ├── v1-overview
        │   ├── definition.jsonc
        │   └── translations
        │       ├── de.json
        │       ├── en.json
        │       └── fr.json
        ├── v1-brand
        │   ├── definition.jsonc
        │   └── translations
        │       └── en.json
        ├── v1-categories
        │   ├── definition.jsonc
        │   └── translations
        │       └── en.json
        ├── v1-duplicate-of
        │   ├── definition.jsonc
        │   └── translations
        │       └── en.json
        ├── v1-fitting
        │   ├── definition.jsonc
        │   └── translations
        │       └── en.json
        ├── v1-brightness
        │   ├── definition.jsonc
        │   └── translations
        │       ├── de.json
        │       └── en.json
        └── v1-name
            ├── definition.jsonc
            └── translations
                ├── de.json
                ├── en.json
                └── nl.json
```

- trait definitions are `definition.jsonc`, allowing comments
- every other file (translations, values, links) is `.json`
- trait values are encoded as follows

  | encoding             | path                                                      | contents                                                                                              |
  | -------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
  | `value`              | `<trait>.json`                                            | `{ "value": "foo", "source": { "kind": "inferred" } }`                                                |
  | `value`              | `<trait>.json`, `values` in order with `pattern.multiple` | `{ "values": ["zigbee", "thread"], "source": { "kind": "inferred" } }`                                |
  | `link`               | `<trait>.json`                                            | `{ "link": "entity:brand:<id>", "source": { "kind": "community" } }`                                  |
  | `link`               | `<trait>.json`, `links` in order with `pattern.multiple`  | `{ "links": ["entity:category:bulb", "entity:category:lighting"], "source": { "kind": "inferred" } }` |
  | `multilingual-value` | `<trait>/<language>.json`, one per language               | `{ "value": "Bulb with adjustable white.", "source": { "kind": "community" } }`                       |

- `<language>` placeholders are bcp 47 tags in canonical form, e.g. `en`, `de-CH`
- links (`→` above) refer to their target by `<scheme>:<kind>:<id>` as of the trait's resource, e.g. `entity:brand:<id>` of `entity-brand`, `trait:device:<id>` of `trait-device`, and carry a `source` like values do

## traits

each living at `traits/devices/<id>/` with `definition.jsonc` and at a minimum `translations/en.json`

- identifiers are kebab-case, option identifiers as well
- min / max pairs are folded into `range` traits, except where only an upper bound exists
- `definition.jsonc` holds type, unit, bounds and option identifiers, `translations/<language>.json` holds label, description and option titles
- a picker's `resource` states what it picks from through its `type`, which alone determines the encoding of its values: `internal` resources living in the tree (`entity-brand`, `entity-device`, `entity-category`, `trait-device`) are linked, `external` ones (`csa-vendor`, `category-ha`, `matter-device-type`) and `none` (static options) are picked by id
- `trait-device` ids omit their entity kind (`<id>`, resolving to `traits/devices/<id>`)

definition types, `$schema` omitted from the examples:

- `toggle`: boolean, encoding `value`
  ```json
  { "type": "toggle" }
  ```
  `<trait>.json`
  ```json
  { "value": true, "source": { "kind": "inferred" } }
  ```
- `number`: single number, optional `unit`, `pattern.step` (`1` for integers) and `pattern.bounds` (inclusive, either side open), encoding `value`
  ```json
  {
    "type": "number",
    "pattern": {
      "step": 1,
      "bounds": { "min": 1 }
    }
  }
  ```
  `<trait>.json`
  ```json
  { "value": 4, "source": { "kind": "community" } }
  ```
- `range`: min / max pair within `pattern.bounds`, either side open when absent, optional `unit`, encoding `value`
  ```json
  {
    "type": "range",
    "unit": "%",
    "pattern": {
      "bounds": { "min": 0, "max": 100 }
    }
  }
  ```
  `<trait>.json`
  ```json
  { "value": { "min": 10, "max": 90 }, "source": { "kind": "community" } }
  ```
- `text`: free text, `pattern.multiline`, `pattern.length`, `pattern.regex` (with `kind` `whole` matching the value as a whole, e.g. urls), encoding `value`, `multilingual-value` when `translated`
  ```json
  {
    "type": "text",
    "translated": true,
    "pattern": { "multiline": true }
  }
  ```
  `<trait>/en.json`
  ```json
  { "value": "Bulb with adjustable white.", "source": { "kind": "community" } }
  ```
- `picker`, resource `none`: one of static `options` (titles in `translations/<language>.json` under `options.<id>.title`), several with `pattern.multiple` (held as `values` in place of a `value`), encoding `value`
  ```json
  {
    "type": "picker",
    "resource": { "type": "none" },
    "options": [{ "id": "first" }, { "id": "second" }],
    "pattern": { "multiple": false }
  }
  ```
  `<trait>.json`
  ```json
  { "value": "first", "source": { "kind": "community" } }
  ```
- `picker`, resource `external` (`id` one of `csa-vendor`, `category-ha`, `matter-device-type`): ids of resources outside the tree, encoding `value`, held as `values` with `pattern.multiple`
  ```json
  {
    "type": "picker",
    "resource": { "type": "external", "id": "csa-vendor" },
    "pattern": { "multiple": true }
  }
  ```
  `<trait>.json`
  ```json
  { "values": [4107, 4447], "source": { "kind": "database", "value": "csa" } }
  ```
- `picker`, resource `internal` (`id` one of `entity-brand`, `entity-device`, `entity-category`, `trait-device`): entities or traits living in the tree, encoding `link`, holding `links` in place of a `link` with `pattern.multiple`
  ```json
  {
    "type": "picker",
    "resource": { "type": "internal", "id": "entity-category" },
    "pattern": { "multiple": true }
  }
  ```
  `<trait>.json`
  ```json
  {
    "links": ["entity:category:bulb", "entity:category:lighting"],
    "source": { "kind": "inferred" }
  }
  ```
