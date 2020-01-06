There are two ways to control navigation items in the layout. If a `settings/layout` document exists and it has a `navigation` property it's used for defining what items are shown in the navigation. If that's not the case all of the modules are listed in the navigation. 

## Layout Document

This is the schema for the `settings/layout` document. 

```
{
  "properties": {
    "navigation": {}
  }
}
```

## Modules

When no `settings/layout` exists or its `navigation` property is missing all of the modules are listed instead. The system shows the icon defined in `layout/icon` or the default `folder_open` icon. Modules in the layout are ordered based on the value of the `layout/order` property.