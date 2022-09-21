# Entase API
Entase offers web API via HTTPS protocol which is following the REST pattern with resource oriented URLs. It accepts ``form-encoded`` requests and returns ``JSON`` responses. 
<br><br>

## Authentication
Every request to the API must be authenticated with an API key. API keys are either public (to be used on front-end) or secret (to be used on the back-end). Keys are passed via **Bearer** or **Basic** authentication scheme.

**Bearer auth example:**
```
Authorization: Bearer your_api_key
```

**Basic auth example (api key as username with blank password):**
```
Authorization: Basic eW91cl9hcGlfa2V5Og==
```

**Curl example:**
```console
$ curl https://api.entase.bg/v2/productions -u your_api_key:
# With column on the end
```

_Note: Currently API keys are retrieved by requesting the support._
<br><br>

## Error codes
As resource oriented, the API is returning standard HTTP errors codes.
* ``200`` - OK.
* ``400`` - General error.
* ``401`` - Unauthorized. Invalid API key.
* ``403`` - Unauthorized. No permissions.
* ``404`` - Resource not found.
* ``5xx`` - Internal server error. Very unusual.
<br><br>

## ObjectCollection and ObjectCursor