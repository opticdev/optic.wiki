# Feature

Optic String-Format Differ

# Description

The OpenAPI specification supports specifying formats and patterns on string
data declarations. This feature allows Optic to match, alert, and recommend on
requests with string data which doesn't conform to the declared string format,
and recommend changes in specific contexts. _Note: Patterns are
out-of-scope for this feature._

# Supported OAS String Formats

- date
- time
- date-time
- uri
- email
- hostname
- password
- ipv4
- ipv6
- uuid
- binary
- byte

# Scope

The application of this feature applies exclusively to HTTTP requests and
responses with JSON payloads, typically requested via a POST, PUT, PATCH, or
DELETE HTTP method.

# Context

This is the most likely entrypoint for this logic:

https://github.com/opticdev/optic/blob/3b5ef33a35a429879c69ccda1dcaf97a5a994acf/core/src/main/scala/com/useoptic/diff/ShapeDiffer.scala#L65-L71

# Considerations

- *Supported Formats by Version*

There may be a need to research which OAS versions support which built-in
formats, and engineer format-recommendations based on that.

- *Request Payload, No Format in Spec*

Optic receives an HTTP request with a JSON payload with some nested string
data. The spec associated with the request matches but doesn't contain any
format declaration. Does Optic run the data through an algorithm and recommend
an appropriate format?

- *Request Payload, Bad Formatting*

Optic receives an HTTP request with a JSON payload with some nested string
data. The spec associated with the request fails validation as the data doesn't
conform to the format declaration. Does Optic make any recommendations given
that it's simply a validation failure?

- *Response Payload, No Format in Spec*

Optic receives an HTTP response from the downstream service with a JSON payload
with some nested string data. The spec associated with the response matches but
doesn't contain any format declaration. Does Optic run the data through an
algorithm and recommend an appropriate format?

- *Response Payload, Bad Formatting*

Optic receives an HTTP response from the downstream service with a JSON payload
with some nested string data. The spec associated with the response fails
validation as the data doesn't conform to the format declaration. Does Optic
make any recommendations given that it's simply a validation failure? Does
Optic run the data through an algorithm and recommend an appropriate format?