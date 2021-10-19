While running `Automatiqal` emits few events:

- `task:result` - emitted after each task result. The payload contains the result only for the task that emits it
- `runbook:result` - emit after each task result and after all tasks are processed. The payload contains the current result set for the run book. Its an array of task results
- `runbook:log` - emits general information - when task are starting and finishing, run book started and finished, informs if error is occurred. No details about task results, error details etc are send here
- `error` - if any error is occurred during the process. If this event is emitted then the runbook will exit/stop right after this event

```javascript
automatiqal.emitter.on("task:result", function (result) {
  // triggered after each task
  // "result" variable contains data only for the current task
  console.log(result);
});
```

```javascript
automatiqal.emitter.on("runbook:result", function (result) {
  // triggered after each task and at the end of the runbook
  // "result" variable will incrementally contains data for all tasks
  console.log(result);
});
```

```javascript
automatiqal.emitter.on("runbook:log", function (log) {
  // emits log data about the general status of the runbook
  // for example:
  // 2021-01-01 10:00:00 Runbook started!,
  // 2021-01-01 10:00:10 task "[Task Name 1]" started,
  // 2021-01-01 10:01:00 task "[Task Name 1]" ended,
  // 2021-01-01 10:01:10 task "[Task Name 2]" started,
  // 2021-01-01 10:01:30 task "[Task Name 2]" ended,
  // 2021-01-01 10:01:32 Runbook complete!
  console.log(log);
});
```

```javascript
automatiqal.emitter.on("error", function (error) {
  // triggered in case of task failure
  console.log(error);
});
```
