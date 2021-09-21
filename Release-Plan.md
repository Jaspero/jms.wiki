# Breaking Changes

### Replace stringified functions with actual JS implementation
These include stringified functions in actions, pipeArguments, formatOn hooks, etc.

### Unify `table.tableColumns.pipe` and `table.tableColumns.pipeArguments` under single property: `pipe`

#### Example
````
pipe: ['uppercase', 'custom'],
  pipeArguments: {
      1: `(item) => '<a href=' + val + '>' + val + '</a>'`
  }
````

````
pipe: ['uppercase', (word) => `<a href="${word}">${word}</a>`]
````

### Firestore-like Authentication in Modules

#### Example
````
authorization: {
    '/': {
        'read': 'admin()',
        'read, write': 'admin() || owner()'
    },
    '/payments/{payment=**}': {
        'read': 'admin()'
    }
}
````

### Rename `table.tableColumns` to `table.columns`

### Export schema-forms Types and use them in Modules

### Reconfigure DB Service to accept object instead of multiple parameters

### Rename property name `dynamicFilter` in select->populate.
Name may be misleading, actual dynamic filter implementation is not available.

### Extend disableOn property to also accept function instances

### Save Firestore Document Ref to db instead of UID

## Additional

- Conditional segments, like "show" are edited in layout while disabling field is done in definitions
- columnsDesktop defined in definitions, not layout
- Add breadcrumbs on single instance
