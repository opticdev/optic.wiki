```yaml
# Configure how `optic run` resolves external `$refs` in OpenAPI specs 
external_refs:
  resolve_headers:
    # Add headers to `$refs` matching a URL prefix. Handlebar templates are supported. For details,
    # https://www.useoptic.com/docs/advanced-configuration-reference#templating-opticyml
    - url_prefix: 'https://gitlab.com'
      headers:
        Authorization: 'Bearer {{TOKEN}}'

# Configure `optic capture`
capture:
  # The path to your OpenAPI spec
  openapi.yml:
    # The `server` block describes how to run your API.
    server:
      # OPTIONAL: The command to start your API. If omitted, it is assumed
      # your API is already running or will be started externally.
      command: go run main.go

      # REQUIRED: The URL where your API is accepting requests.
      url: http://localhost:8080

      # OPTIONAL: The path to perform readiness checking against.
      ready_endpoint: /

      # OPTIONAL: The interval to perform readiness checks.
      ready_interval: 250 # ms

      # OPTIONAL: The length of time to wait for a successful readiness check.
      ready_timeout: 5_000 # ms

    # The `requests` block describes how Optic should generate requests to your API.
    # One or both of `requests.run` and `requests.send` are required.
    requests:

      # Run a command that generates traffic.
      run:
        # This could be your tests, a script, etc., that generates traffic to Optic.
        command: go test ./...

      # Have Optic make requests directly.
      send:
        - path: /users/create               # Required
          method: POST                      # Optional, default "GET"
          data:                             # Optional
            name: Hank
          headers:                          # Optional
            authorization: bearer {{TOKEN}}
            content-type: application/json  # If omitted, defaults to "application/json; charset=UTF-8"
```