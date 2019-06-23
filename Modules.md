A module represents a collection in the database. It consists of three
configurations a **schema**, **layout** and **definitions**.

## Schema

The schema is a standard [JSON Schema](https://json-schema.org/) it's used
to define the format of documents in the collection.

### Example

```JSON
{
  "properties": {
    "name": {
      "type": "string"
    },
    "age": {
      "type": "number"
    }
  }
}
```

## Layout

The layout is used for configuring how the schema is displayed in the overview and form segments.
Below is the layout definition:

```ts
{
  icon?: string;
  table?: {
    sort?: TableSort;
    tableColumns?: TableColumn[];
  };
  instance: {
    segments: InstanceSegment[];
  };
  sortModule?: SortModule;
}
```

**Table Column**

```ts
{
  /**
   * This flags indicates that the column
   * should be turned in to a form control
   * if it's true the key property needs
   * to be a string
   */
  control?: boolean;

  key: string | string[];
  label?: string;
  pipe?: PipeType;
  pipeArguments?: any[];
  sortable?: boolean;
  join?: string;
  nestedColumns?: NestedTableColumn[];
}
```

**Instance Segments**

**Sort Module**

### Example

## Definitions

This configuration is sued for defining addition field based options. Changing the label or
what component is used to represent the field in the form. The `ModuleDefinition` looks like this:

| Property     | Type   | Description                                                                                                                                              | Default                                        |
| ------------ | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| label        | string | Label of the field                                                                                                                                       | uses the name of the property                  |
| hint         | string | Shows a hint below the field if defined                                                                                                                  | -                                              |
| defaultValue | any    | What the value of the field should be if empty                                                                                                           | -                                              |
| component    | object | `{type: string, configuration: any}` - The `type` defines the field to use and the `configuration` is used for any additional component specific options | What ever is the default for the property type |

**Component Types**

| Name  | Selector | Description    | Configuration Options               |
| ----- | -------- | -------------- | ----------------------------------- |
| Input | input    | A simple input | `{type: 'text', 'number', 'email'}` |

### Example

```JSON
{
  "/name": {
    "label": "Name",
    "defaultValue": "John"
  },
  "/age": {
    "label": "Age",
    "component": {
      "type": "slider"
    }
  }
}
```