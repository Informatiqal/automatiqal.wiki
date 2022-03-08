## Error handling

`onError` object can be attached to each task. This section will be ran if the current task is completed with error.

### Rollback scenario

Lets imagine the following sequence:

- import brand new application
- publish the imported app into stream
- the publish operation returns an error (the stream do not exists)

The result of the above will be that there will be an app imported. What about if in this scenario we want to remove the imported app (to not leave it as an "orphan" content).

This is one example where the `onError` section can be used:

```javascript
{
  ...
  tasks: [
      {
          name: "Import new application",
          operation: "app.upload",
          details: {
              name: "Imported app"
          }
      },
      {
          name: "Publish application",
          operation: "app.publish",
          source: "Import new application",
          details: {
              stream: "Non existing stream"
          },
          onError: {
              // multiple tasks can be specified
              // each onError task can have its own onError tasks ;)
              tasks: [
                  {
                      name: "Clean imported app",
                      operation: "app.remove",
                      source: "Import new application",
                  }
              ]
          }
      }
  ]
}
```

### Ignore scenario

Another case for `onError` section is to suppress the error and continue with the execution. If we assume the above example (import and publish an app) but its irrelevant if the app is successfully published or not. In this case we can provide `ignore: true` value inside the `onError` block

```javascript
{
  ...
  tasks: [
      {
          name: "Import new application",
          operation: "app.upload",
          details: {
              name: "Imported app"
          }
      },
      {
          name: "Publish application",
          operation: "app.publish",
          source: "Import new application",
          details: {
              stream: "Non existing stream"
          },
          onError: {
              ignore: true
          }
      }
      ...
  ]
}
```

### Force exit

Another option is `exit: true`. Allows user-defined/controlled exit

### Hierarchy

`Automatiqal` will not throw an error if all parameters exists inside the `onError` block. The following is a valid runbook:

```javascript
{
  ...
  {
      onError: {
          ignore: true,
          exit: true,
          tasks: [...]
      }
  }
  ...
}
```

But there is an order of how the parameters are processed:

1. `ignore`
2. `exit`
3. `tasks`

In the above example the `onError` block will be ignored (error suppression) because `ignore: true` is present.

### Initial checks and onError

All tasks are subject of initial checks (duplicated task names, missing/wrong operation name etc) and this include the tasks inside `onError` blocks. When the initial checks are performed the whole runbook is "flatten" (`onError` tasks are pushed to the same level as the "regular" tasks) and because of this the `onError` tasks have to follow the same rules are the "regular" tasks
