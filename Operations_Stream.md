## Stream

Base repository endpoint: `qrs/stream`

> Details marked in **bold** are mandatory

- `stream.create`

  - details
    - **name `string`**
    - tags (optional) `[string]`
    - customProperties (optional) `[string]` (each element in format `cpName=cpValue`)
    - owner (optional) `string`

- `stream.get`

  - **filter `string`**

- `stream.getAll`

- `stream.remove`

  - filter/source required

- `stream.update`

  - filter/source required
  - options
    - appendCustomProps (optional) `bool`
    - appendTags (optional) `bool`
  - details
    - name (optional) `string`
    - tags (optional) `[string]`
    - customProperties (optional) `[string]` (each element in format `cpName=cpValue`)
    - owner (optional) `string`
