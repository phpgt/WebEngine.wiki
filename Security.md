WebEngine helps with a number of sensible defaults, but no framework removes the need for secure engineering. Security is an ongoing part of the work, not a one-time setting.

## Areas to cover

The main areas to keep in view are:

- CSRF protection
- session and cookie safety
- input validation
- output handling
- secrets and configuration
- server configuration

These are not separate from ordinary application work. They are part of it.

## WebEngine-specific safety features

WebEngine already gives us some useful pieces:

- protected globals to reduce accidental request-data leakage
- structured input handling instead of raw superglobals
- a request lifecycle that keeps the entry points predictable
- built-in support for secure patterns such as CSRF protection

If you want the CSRF component details, those are documented at https://www.php.gt/docs/Csrf/Home/.

## Default response headers

You can set headers for your application's responses in `config.ini`:

```ini
[security]
default_headers="Access-Control-Allow-Origin: https://client.example; X-Content-Type-Options: nosniff"
```

Choose values that suit your application. These defaults apply to HTML, JSON, errors, schema validation failures and redirects. Leave the setting empty or unset to keep the usual behaviour.

Headers set by your response logic or PHP's `header()` take priority, even if their names use different capitalisation. Defaults leave existing header values and status codes unchanged.

Separate each header with a semicolon followed by another `Name: value` pair. Semicolons within Content Security Policy (CSP) directives and quoted values are kept. If you repeat a default header, the last value is used. Invalid entries are ignored.

For cross-origin requests (CORS), choose an allowed origin that matches your client. Enable the optional preflight handling below when browser clients need permission to send methods or headers such as `Authorization`.

Static files served directly by your web server use that server's header settings.

See [[Configuration reference#Config section: security]] for the related settings.

## CORS preflights

Preflight handling is opt-in. Set `cors_preflight=true` and declare the allowed
origin, methods and request headers in `default_headers`:

```ini
[security]
cors_preflight=true
default_headers="Access-Control-Allow-Origin: https://api.horse; Access-Control-Allow-Methods: GET, POST, OPTIONS; Access-Control-Allow-Headers: Authorization, Content-Type"
```

An `OPTIONS` request with both `Origin` and `Access-Control-Request-Method` is
checked before redirects, routing, authentication and schema validation. An
allowed preflight gets an empty HTTP 204 response; a disallowed origin, method
or requested header gets an empty HTTP 403 response. It never executes endpoint
logic or changes application data.

Origins must match the configured value, or `*` when credentials are not enabled.
Methods and headers must be listed explicitly; header names are compared without
regard to case. Include `Authorization` explicitly for bearer tokens. Missing
allow-lists do not grant permission. Preflight responses include `Vary` for the
origin, requested method and requested headers, preserving existing `Vary` values.

The default is `cors_preflight=false`, preserving existing OPTIONS routing.
Ordinary OPTIONS requests without the preflight headers also use normal routing.
The policy is application-wide; a successful preflight does not establish that
an endpoint exists or authorise the subsequent request. Actual requests retain
normal routing, trailing-slash redirects, authentication and schema checks. Use
the canonical URL, such as `/info/`, in browser clients.

## Common mistakes to avoid

Common mistakes include leaving debug features enabled in production, trusting raw user input, binding HTML when plain text would be safer, and mixing sensitive logic into page views.

It is also worth treating server configuration as part of application security. A perfectly written page is not much help if the wrong files are publicly reachable.

*****

In the reference chapter, we will cover the [[gt commands]].
