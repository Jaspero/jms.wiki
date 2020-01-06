There are two ways to control navigation items in the layout. If a `settings/layout` document exists and it has a `navigation` property it's used for defining what items are shown in the navigation. If that's not the case all of the modules are listed in the navigation. 

## Layout Document

This is the schema for the `settings/layout` document. 

```json
{
  "definitions": {
    "item": {
      "type": "object",
      "properties": {
        "label": {
          "type": "string"
        },
        "value": {
          "type": "string"
        },
        "icon": {
          "type": "string"
        },
        "type": {
          "type": "string",
          "enum": ["expandable", "expanded", "link", "empty"]
        },
        "children": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/item"
          }
        },
        "authorization": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "required": [
        "label"
      ]
    }
  },
  "properties": {
    "navigation": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/item"
      }
    }
  }
}
```

If navigation items exist they are used rather then the modules. Both the `layout/order` and `layout/icon` values from a module are ignored.

### Navigation Types

- __expandable__ - A navigation segment intended to always have `children` that can be expanded/collapsed to show its children. The item doesn't need a `value` property and it's ignored if present. Clicking on the item toggles its expanded state.
- __expanded__ - Unlike `expandable` this type is always `expanded` and can't be toggled. It can also optionally have a `value` in which case it acts like a `link` as well. 
- __link__ - A navigation item that is a link pointing to the `value`.
-__empty__ - A navigation item that has no interaction.

## Modules

When no `settings/layout` exists or its `navigation` property is missing all of the modules are listed instead. The system shows the icon defined in `layout/icon` or the default `folder_open` icon. Modules in the layout are ordered based on the value of the `layout/order` property.