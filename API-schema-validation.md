You can use a JSON Schema to check the data your API receives and returns. This helps you catch unexpected input before your logic runs and check that responses have the shape your clients expect.

To get started, place a schema file beside your API endpoint's PHP file. WebEngine finds it automatically.
For example, `api/users.php` can have `api/users.schema.json`. For index and dynamic
routes, use the matched endpoint's filename: `api/users/index.schema.json` and
`api/users/@id.schema.json`. WebEngine selects the schema from the endpoint file, rather than a shared
`_common.php` file. HTML routes continue to work as usual.

## Configuration

```ini
[view]
api_schema_required=false
api_schema_extension=json,schema.json,jsonschema
```

You can add schemas at your own pace: with the default settings, endpoints without
a schema continue to work as usual. When you are ready to require a schema for
every JSON API endpoint, set `api_schema_required=true` in your [[configuration]].
This requires a schema document, not a definition for every method or direction.
Unknown routes still return 404.

`api_schema_extension` is a comma-separated list of suffixes, checked in order.
WebEngine uses the first file it finds. For `api/users.php`, the defaults try
`api/users.json`, `api/users.schema.json`, then `api/users.jsonschema`.
You can choose another order or add your own suffixes. If that file is invalid,
WebEngine reports an error instead of trying the next suffix.

## Schema document

Put your request and response schemas under `definitions`, as in the example
below. Use Draft 7 with the bundled PHP.Gt/Json validator; this is also the default
when you leave out `$schema`.

Support for other JSON Schema versions depends on your installed validator.
If its meta-schema (the schema used to check your schema document) is unavailable,
WebEngine returns `api-schema-invalid`.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "definitions": {
    "request-post": {
      "type": "object",
      "properties": {
        "body": {
          "type": "object",
          "properties": {
            "name": { "type": "string", "minLength": 1 }
          },
          "required": ["name"],
          "additionalProperties": false
        }
      }
    },
    "response": {
      "type": "object",
      "properties": {
        "name": { "type": "string" }
      },
      "required": ["name"],
      "additionalProperties": false
    },
    "response-error": {
      "type": "object",
      "properties": {
        "error": { "type": "string" }
      },
      "required": ["error"]
    }
  }
}
```

For requests and responses, you can define rules for a particular HTTP method
or share rules across methods. WebEngine looks for the method name in lower case
first, then uses the shared definition:

| Direction | GET | POST | Other methods |
| --- | --- | --- | --- |
| Request | `request-get`, then `request` | `request-post`, then `request` | `request-<method>`, then `request` |
| Response | `response-get`, then `response` | `response-post`, then `response` | `response-<method>`, then `response` |

The method-specific definition replaces the generic definition. Use `$ref` or
`allOf` when you want to share rules between definitions. Request and response
selection are independent, so different requests can share one response schema.
A missing definition skips validation for that direction. Definitions do not
restrict HTTP methods; endpoint logic or routing still decides which methods
are allowed. The selection rule works for any method the HTTP layer accepts.

For an endpoint response with HTTP status 400 or above, `response-error` takes
precedence when present. Otherwise the usual method-specific/generic response
selection applies, including to errors. This also applies to
`JSONDocument::error()`, which is validated before its early response is sent.

The top level of the document groups your definitions together. WebEngine
validates the data against only the selected definition, rather than the whole document. Local and relative external `$ref` values resolve from the original
schema file, so shared payload schemas can live in another directory. Meta-schema
validation checks the document before endpoint logic runs. References are
resolved by PHP.Gt/Json when the selected definition is used.

## Request data

Request definitions check an object with three parts: `query`, `body` and
`headers`. For example:

```json
{
  "query": { "page": "1" },
  "body": { "name": "Alice" },
  "headers": {
    "content-type": "application/x-www-form-urlencoded",
    "authorization": "Bearer example-token"
  }
}
```

- `query` contains URL parameters. Values retain their parsed PHP input types,
  normally strings or arrays of strings.
- `body` contains parsed form fields for form submissions. For
  `application/json` or a media type ending in `+json`, it contains the decoded
  JSON value, preserving numbers, booleans, arrays and null. An absent body is
  an empty object. Other raw body formats and uploaded file contents are not
  included; only their parsed form fields, if any, appear here.
- `headers` contains lowercase names and string values. Multiple values are
  joined with `, `.

Absent query parameters, form bodies and headers are represented by `{}`.
Reading a JSON body for validation restores the stream's position so logic can
still read it. This does not populate form fields from JSON: logic should use
`Input::getBodyJson()` or the body stream for JSON requests.

Validation runs before all endpoint lifecycle functions and shared logic.
Your application still needs to handle authentication, authorisation, resource
ownership and business rules. Response validation happens after normal logic
and before the JSON document is streamed; it cannot roll back writes made by
endpoint logic.

## Failure responses

If validation fails, WebEngine returns a JSON response with
`Content-Type: application/json`. You can use these stable codes to handle each case:

| HTTP status | `code` | Meaning |
| --- | --- | --- |
| 400 | `api-schema-request-invalid` | The request data does not match the schema, or the JSON body is invalid. Logic does not run. |
| 500 | `api-schema-response-invalid` | Endpoint output does not match the selected response schema or is not valid JSON. Invalid output is not streamed. |
| 500 | `api-schema-required` | A schema is required but no file with a configured suffix exists beside the endpoint. Logic does not run. |
| 500 | `api-schema-invalid` | The schema document is malformed, fails meta-schema validation, lacks an object of `definitions`, or its selected references cannot be resolved. |

For example, a missing `name` body field returns:

```json
{
  "error": "Request does not match API schema.",
  "code": "api-schema-request-invalid",
  "errors": {
    "/body/name": "The property name is required"
  }
}
```

`errors` maps JSON Pointer paths to validation messages; use
the code and paths in your client code, as the wording of validation messages may change. These
messages describe schema constraints; request values and the full schema are not
included. Server failures expose only `error` and `code`; diagnostics are logged
on the server. The error response has the same structure in development and production.

WebEngine sends schema validation errors directly, without applying endpoint
response schemas or custom error pages. This avoids another validation failure
while reporting the original problem. Endpoint-generated error
responses still use the response-selection rules above. Existing non-schema
exception handling is unchanged.

For more about building API endpoints, see [[API responses]].
