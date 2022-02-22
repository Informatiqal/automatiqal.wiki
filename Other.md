# Other

## Setting custom properties values

When setting custom properties values (updating or creating a object) the values should be in `cp_name=cp_value` format.

For example:

- we have two custom properties:
  - `Department` with values:
    - `Sales`
    - `Development`
  - `Region` with values:
    - `EMEA`
    - `North America`
    - `Asia`
- we want to set `Development` and `EMEA`, `North America`
- the

  ```javascript
  ...
  "details":
    {
        "customProperties": [
            "Department=Development",
            "Region=EMEA",
            "Region=North America"
    ]}
  ...

  ```

## Appending custom properties and tags

By default `Automatiqal` will overwrite the existing custom properties and tags with the provided ones. If we want to append instead of overwrite then we'll have to provide `options` section. There are two boolean properties that can be set in this instance - `appendTags` and `appendCustomProps` (both default to `false`):

```javascript
...
"options": {
    "appendCustomProps": true,
    "appendTags": true
},
"details": {...}
...

```

Once these are set to `true`, `Automatiqal` will then append the provided values to the object. `Automatiqal` will only append the non-existing values

## Update/Remove multiple objects

By default `Automatiqal` will stop execution of any update or delete operations on multiple objects. For example if we want to update all apps, using `app.GetAll` operation as a source `Automatiqal` will throw an error.

To allow update/remove of multiple objects the task options should set `allowMultiple: true`. For example:

```javascript
  {
    name: "Get all apps",
    operation: "app.getAll"
  },
  {
    name: "Update all apps",
    source: "Get all apps",
    options: {
      allowMultiple: true, // allow operations on multiple objects
    },
    details: {
      customProperties: [
        "NewCustomProperty=value 1",
        "NewCustomProperty=value 2",
      ],
    },
  },
```
