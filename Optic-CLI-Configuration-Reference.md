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
    requests:
      ##############################################################
      # Only one of the following run blocks can be used at a time #
      ##############################################################

      run:
        command: go test ./... -count=1

      # run:
      #   command: sh examples/curl/curl.sh

      # run:
      #   command: sh examples/httpie/httpie.sh

      # run:
      #   command: hurl examples/hurl/*.hurl
      #   proxy_variable: HURL_OPTIC_PROXY

      # run:
      #   command: hopp test -e examples/hoppscotch/optic.env.json examples/hoppscotch/optic-example-collection.json

      # the requests below will be made by Optic and are equivalent to the requests.run examples above
      # send:
      #   - path: /
      #   - path: /users
      #   - path: /users/create
      #     method: POST
      #     data:
      #       name: Hank
```