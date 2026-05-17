// TODO: Rename this to Errors and logging (updating references)
// TODO: Add section to explain how to create custom error pages for 404, 500, etc.
// TODO: Add section on how to use the logger

When a request fails, WebEngine tries to turn that failure into a useful HTTP response rather than leaving PHP to dump raw output at the browser.

## Error types

Common error types include:

- missing pages
- application exceptions
- validation and user-facing failures
- configuration problems

Not all of these should be shown to the user in the same way, which is why the framework distinguishes them while handling the request.

## Error rendering

WebEngine can render application-specific error pages where they exist. If that fails too, it falls back to a simpler error response.

Development and production should behave differently here. Development needs detail. Production needs safety and clarity.

## Logging and diagnosis

Errors are logged as part of the request lifecycle. When diagnosing a problem, usually start by checking:

- the request path
- the matching page files
- recent configuration changes
- the application logs

Avoid leaking sensitive stack details to the browser in production responses.

*****

The final reference page is [[project structure reference]].
