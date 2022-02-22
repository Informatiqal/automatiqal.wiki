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
    operation: "app.update",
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

## Filter and source

Some tasks require input data. The data can be passed by either `filter` or `source` properties:

### Filter

Uses [Qlik Repo API filtering](https://help.qlik.com/en-US/sense-developer/May2021/Subsystems/RepositoryServiceAPI/Content/Sense_RepositoryServiceAPI/RepositoryServiceAPI-Filtering.htm) syntax to retrieve the required data from the Repository itself before execute the task.

For example:

```javascript
{
  name: "Update all apps in 'Monitoring apps' Stream",
  operation: "app.update",
  filter: "stream.name eq 'Monitoring apps'",
  ...
}
```

```javascript
{
  name: "Update all apps with custom property",
  operation: "app.update",
  filter: "@TestCustomProp eq 'Value 1' or @TestCustomProp eq 'Value 2'",
  ...
}
```

### Source

Source is used to specify that the input data, for the current task, is the result from previous executed task.

For example:

```javascript
{
  name: "Get all apps filter",
  operation: "app.get",
  filter: "stream.name eq 'Monitoring apps'",
},
{
  name: "Update all apps in 'Monitoring apps' Stream",
  operation: "app.update",
  source: "Get all apps filter",
  ...
}
```

In the example above the second task will use the result from the first task (`Get all apps filter`) and update only the apps returned by the it.
