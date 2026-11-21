When a request fails, WebEngine tries to turn that failure into a useful HTTP response rather than leaving PHP to dump raw output at the browser.

## Error types

Common error types include:

- missing pages
- application exceptions
- validation and user-facing failures
- configuration problems

Not all of these should be shown to the user in the same way, which is why WebEngine distinguishes them while handling the request.

## Error rendering

WebEngine first tries to render an application-specific error page. If that fails too, it falls back to a simpler built-in error response.

Development and production should behave differently here. Development needs detail. Production needs safety and clarity.

### Custom error pages

Custom error pages live in the directory configured by `app.error_page_dir`, which defaults to `page/_error`.

Create one HTML file per HTTP status code you want to handle, for example:

- `page/_error/404.html`
- `page/_error/500.html`
- `page/_error/403.html`

When an exception resolves to one of those status codes, WebEngine will try to render the matching page. If no matching template exists, it falls back to the built-in error response.

In development mode, fallback 404 responses include a hint showing the missing error page path. In production mode, that extra detail is suppressed.

See [[Configuration reference#Config section: app]] for the `error_page_dir` setting.

### Friendly development context

For recognised errors, WebEngine adds an explanation, a suggested action and a documentation link alongside the original exception. For example, a missing class import in page logic can otherwise appear as a service-container error mentioning a generated `GT\AppLogic` namespace. See [[class imports in page logic]] for the cause and fix.

The built-in HTML fallback shows this guidance above the original exception. JSON fallback responses expose a `context` object containing `message`, `suggestion` and `documentationUrl`, while retaining the existing `error`, `status`, `type` and diagnostic detail fields.

Custom HTML error pages can opt in with these bindings:

```html
<section data-element="errorContext">
	<p data-bind:text="errorContext"></p>
	<p data-bind:text="errorSuggestion"></p>
	<a data-bind:href="errorDocumentationUrl">Read more in the documentation</a>
</section>
<p data-bind:text></p>
<pre data-bind:text="trace"></pre>
```

The unnamed text binding retains the original exception message. The optional section is removed during document cleanup when no guidance applies. Guidance is only bound in development mode and is omitted when `app.production` is enabled.

`GT\WebEngine\Debug\ExceptionContextProvider` matches exception types and messages and returns an optional `ExceptionContext`. This keeps diagnostic rules separate from HTML and JSON rendering, providing a common place to add guidance for other developer errors.

## Logging and diagnosis

Errors are logged as part of the request lifecycle. When diagnosing a problem, usually start by checking:

- the request path
- the matching page files
- recent configuration changes
- the application logs

Avoid leaking sensitive stack details to the browser in production responses.

### Using the logger

The main logger settings live under the `logger` config section.

- `logger.type` selects destinations: `stdout`, `sentry`, or `sentry,stdout`.
- `logger.level` controls the minimum level: one shared value, or one comma-separated value per destination in `logger.type` order.
- `logger.stderr_level` controls when local messages go to `stderr` instead of `stdout`.
- `logger.log_all_requests` enables request logging for normal responses.
- `logger.log_redirects` enables logging for redirect responses.
- `logger.log_404_to_error_log` writes 404 responses to the error log.
- `logger.debug_to_javascript` controls whether buffered debug output is exposed to browser-side JavaScript tooling.

To log a message in application code, import `GT\Logger\Log` and call the method matching the level you want:

```php
use GT\Logger\Log;

Log::debug("Starting import");
Log::info("User signed in");
Log::notice("Request took longer than expected");
Log::warning("Configured fallback was used");
Log::error("Payment provider request failed");
```

You can also attach context data to the log entry:

```php
use GT\Logger\Log;

Log::info("Order created", [
	"orderId" => 4821,
	"userId" => 19,
]);

Log::error("Database query failed", [
	"query" => "select * from invoice where id = ?",
	"invoiceId" => 4821,
]);
```

In practice:

- use `debug` for development detail
- use `info` for normal application events
- use `notice` for unusual but expected situations
- use `warning` when something degraded but the request can continue
- use `error` when part of the request failed
- use higher levels such as `critical`, `alert`, or `emergency` only for severe operational failures

By default, WebEngine logs to standard output and sends higher-severity messages to standard error. That default fits container and process-manager environments well, because log collection is usually already wired to those streams.

For application failures, 5xx exceptions are logged automatically. Client-side failures are treated more quietly: 404s are only logged when `logger.log_404_to_error_log` is enabled, and other handled client errors are not treated as server errors.

### Opting in to framework DEBUG messages

WebEngine's detailed DEBUG messages are grouped behind individual config switches, all off by default. This lets you investigate one area whilst keeping your own `Log::debug()` messages visible.

For example, to see how WebEngine finds HTML components and their optional PHP logic files:

```ini
[logger]
level=debug
debug_html_components=true
```

HTML-only components are perfectly normal; their missing-PHP diagnostic stays quiet unless you enable this switch. Other switches cover requests, routing, logic execution, views, partials, CSRF checks and service loaders.

Each destination must also allow DEBUG messages through its minimum level. These switches do not change exception reporting, higher-severity logs or buffered browser output. See [[Development diagnostics#Choosing framework DEBUG logs]] for the full category list and examples.

For the full list of logger defaults, see [[Configuration reference#Config section: logger]].

## Optional Sentry error reporting

Install `sentry/sentry` in your application (the `sentry/sdk` meta-package also
provides it), then configure your project's `config.ini`:

```ini
[sentry]
dsn=https://YOUR_KEY@app.glitchtip.com/YOUR_PROJECT
environment=production
```

The DSN can point to Sentry or a compatible service such as GlitchTip.
The optional `sentry.environment` is trimmed and included with reported errors.
If missing, empty or whitespace-only, the SDK's default behavior applies:
`SENTRY_ENVIRONMENT` if supplied by the server, otherwise `production`.

WebEngine initializes an SDK client in `Application::start()` when both the SDK
and a nonempty DSN are available. No Sentry initialization in `setup.php` is necessary. Leave the
DSN empty in environments that should not report errors.

Exceptions escaping request logic are reported before the normal error page or
custom error script runs. Failures escaping error-page rendering are also
reported. Expected HTTP responses below 500 are excluded. Reporting failures
do not replace the application's error response. Exceptions caught and handled
by application code still require explicit reporting if desired.

The reporter uses an injected `Sentry\ClientInterface` and PSR-7 request, without
the SDK's global hub or default integrations. WebEngine reports fatal errors
through its shutdown handler once the reporter is initialized. Errors before
initialization are not captured. Performance tracing is not enabled.

Request context includes only the HTTP method and URL without credentials,
query parameters or fragments. Headers, cookies and request bodies are omitted.
Exception messages may still contain sensitive data; review what your application throws.

### Sending logs to Sentry or GlitchTip

Use the existing logger configuration to choose destinations and minimum
severities. To send only error-level and more severe logs remotely:

```ini
[logger]
type=sentry
level=ERROR
```

Use `type=sentry,stdout` to also retain the existing local stdout/stderr output.
`logger.stderr_level` still controls the local stdout/stderr split; it does not
change the Sentry threshold. Destination names and levels are case-insensitive.
The levels, in ascending severity, are `debug`, `info`, `notice`, `warning`,
`error`, `critical`, `alert` and `emergency`. Surrounding whitespace is ignored.
`ERROR` includes `ERROR`, `CRITICAL`, `ALERT` and `EMERGENCY`, but excludes
`WARNING`, `NOTICE`, `INFO` and `DEBUG`. Existing request-logging switches still
control which messages are generated.

One `level` value applies to every destination. To send errors and above to
Sentry while retaining debug and above locally, set one level per destination:

```ini
[logger]
type=sentry,stdout
level=error,debug
stderr_level=error
```

Values are matched by position: reversing `type` to `stdout,sentry` requires
`level=debug,error` for the same result. If the number of levels is neither one
nor the number of destinations, WebEngine throws `LoggerConfigurationException`
during configuration. Repeated destinations use one handler at the lowest of
their configured thresholds.

This uses `sentry.dsn` and `sentry.environment` above and requires a Sentry PHP SDK
with structured logs support (tested with 4.31.0). Logs appear in GlitchTip's Logs
view, not as additional exception issues. Exception reporting remains independent
of `logger.type` and `logger.level`.

Logs are batched in groups of up to 100, flushed at request completion and again
at shutdown for any remaining messages. Messages are limited to 8 KiB. Arbitrary
log context is not forwarded, to avoid exposing request data or credentials;
messages themselves must still be safe to send. If the SDK or DSN is unavailable,
or delivery fails, pending messages fall back to PHP's error log without changing
the application response. No global Sentry hub or superglobal access is required
for log delivery.

*****

The final reference page is [[project structure reference]].
