## App

Base repository endpoint: `qrs/app`

> Details marked in **bold** are mandatory

- `app.copy`

  - filter/source required
  - details
    - `name` (optional) `string`
    - includeCustomProperties (optional) `bool`

- `app.get`

  - **filter `string`**

- `app.getAll`

- `app.publish`

  - filter/source required
  - details
    - **stream `string`**
    - name (optional) `string`

- `app.remove`

  - filter/source required

- `app.switch`

  - filter/source required
  - details
    - **targetAppId `string`**

- `app.update`

  - filter/source required
  - options
    - appendCustomProps (optional) `bool`
    - appendTags (optional) `bool`
  - details
    - name (optional) `string`
    - description (optional) `string`
    - tags (optional) `[string]`
    - customProperties (optional) `[string]` (each element in format `cpName=cpValue`)
    - owner (optional) `string`
    - stream (optional) `string`

- `app.upload`

  - details
    - **name `string`**
    - **file `Buffer`**
    - keepData (optional) `bool`
    - excludeDataConnections (optional) `bool`

- `app.uploadAndReplace`
  - details
    - **name `string`**
    - **file `Buffer`**
    - **targetAppId `string`**
    - keepData (optional) `bool`
