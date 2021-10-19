The runbook object have 3 main areas:

### General

General runbook information

```javascript
{
  name: "My Runbook", // descriptive name of the runbook
  description: "Testing runbook", // (optional) longer description
  edition: "windows", // "windows" (for QSEoW) or "saas"
  ...
```

### Environment

Information about Qlik environment

```javascript
...
environment: {
    port: 4242, // port for communication. For QSEoW 4242 is default if not provided
    host: `my-qlik-host.com`,
    authentication: {
        // check https://github.com/Informatiqal/automatiqal/wiki/Authentication
        // for authentication information
    },
...
```

### Tasks

Array of tasks. The tasks are executed in "order of appearance" one after another

```javascript
// array of tasks
// for info about the different tasks please check:
// https://github.com/Informatiqal/automatiqal/wiki/Tasks
tasks: [];
```
