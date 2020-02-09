## Adding fields

1. Create a new component that extends `FieldComponent`. You should inject `COMPONENT_DATA` in order to receive `FieldData`, most importantly the underlining `FormControl.
2. Add a new `ComponentType`.
3. Map the newly added `ComponentType` to the created component in `COMPONENT_TYPE_COMPONENT_MAP`. 
4. You can now use the new field in a modules `definitions`.