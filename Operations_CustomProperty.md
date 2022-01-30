## Custom Property

Base repository endpoint: `qrs/custompropertydefinition`

> Details marked in **bold** are mandatory

- `customProperty.create`

  - details

    - **name `string`**
    - description (optional) `string`
    - choiceValues (optional) `[string]`
    - objectTypes (optional) `string`. One of:

      - App
      - AnalyticConnection
      - ContentLibrary
      - DataConnection
      - EngineService
      - Extension
      - ServerNodeConfiguration
      - PrintingService
      - ProxyService
      - ReloadTask
      - RepositoryService
      - SchedulerService
      - Stream
      - UserSyncTask
      - User
      - VirtualProxyConfig

    - valueType (optional) `string`

- `customProperty.remove`

  - filter/source required

- `customProperty.update`

  - filter/source required
  - details

    - name (optional) `string`
    - description (optional) `string`
    - choiceValues (optional) `[string]`
    - objectTypes (optional) `string`. One of:

      - App
      - AnalyticConnection
      - ContentLibrary
      - DataConnection
      - EngineService
      - Extension
      - ServerNodeConfiguration
      - PrintingService
      - ProxyService
      - ReloadTask
      - RepositoryService
      - SchedulerService
      - Stream
      - UserSyncTask
      - User
      - VirtualProxyConfig

    - valueType (optional) `string`
