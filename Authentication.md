`Automatiqal CLI` is not performing authentication by itself. In its core the CLI package is using [Qlik REST API](https://github.com/Informatiqal/qlik-rest-api) to communicate with Qlik's APIs and it follows the authentication mechanisms exposed by the REST API package.

In general few authentication objects can be passed:

## Certificates

```JavaScript
import { Automatiqal } from "automatiqal";
import * as https from "https";
import * as fs from "fs";

const cert = fs.readFileSync(`path/to/client.pem`);
const key = fs.readFileSync(`path/to/client_key.pem`);

const httpsAgentCert = new https.Agent({
    rejectUnauthorized: false,
    cert: cert,
    key: key,
});

const runBookConfig = {
    ...
    environment: {
      host: `my-sense-host.com`,
      authentication: {
        user_dir: `USER_DIR`,
        user_name: `UserID`,
      },
  }
  tasks: [...]
};

const automatiqal = new Automatiqal(runBookConfig, httpsAgentCert);
const result = await automatiqal.run();
```

## JWT

```JavaScript
import { Automatiqal } from "automatiqal";

const runBookConfig = {
    ...
    environment: {
      host: `my-sense-host.com`,
      authentication: {
        token: "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2...",
      },
  }
  tasks: [...]
};

const automatiqal = new Automatiqal(runBookConfig);
const result = await automatiqal.run();
```

## Header

```JavaScript
import { Automatiqal } from "automatiqal";

const runBookConfig = {
    ...
    environment: {
      host: `my-sense-host.com`,
      authentication: {
        header: "header-name",
        user: "directory\\user", //(or in whatever format the user is)
      },
  }
  tasks: [...]
};

const automatiqal = new Automatiqal(runBookConfig);
const result = await automatiqal.run();
```

### Session

```JavaScript
import { Automatiqal } from "automatiqal";

const runBookConfig = {
    ...
    environment: {
      host: `my-sense-host.com`,
      authentication: {
        sessionId: "xxxxxxxx-xxx-xxx-xxxx-xxxxxxxxxxxx",
        cookieHeaderName: "X-Qlik-Session", // whatever is set in the virtual proxy
      },
  }
  tasks: [...]
};

const automatiqal = new Automatiqal(runBookConfig);
const result = await automatiqal.run();
```

### Ticket

```JavaScript
import { Automatiqal } from "automatiqal";

const runBookConfig = {
    ...
    environment: {
      host: `my-sense-host.com`,
      authentication: {
        ticket: "some-ticket-value",
      },
  }
  tasks: [...]
};

const automatiqal = new Automatiqal(runBookConfig);
const result = await automatiqal.run();
```
