## Certificate

Base repository endpoint: `qrs/certificatedistribution/exportcertificates`

> Details marked in **bold** are mandatory

- `certificate.export`

  - details
    - **machineNames `[string]`**
    - certificatePassword (optional) `string`
    - includeSecretsKey (optional) `bool`
    - exportFormat (optional) `string` (one of `Windows`, `Pem`)
    - includeCa (optional) `bool`

- `certificate.distributionPathGet`
