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

For cross-origin requests (CORS), choose an allowed origin that matches your client. Your application or web server still needs to handle preflight `OPTIONS` requests, allowed methods and allowed headers.

Static files served directly by your web server use that server's header settings.

See [[Configuration reference#Config section: security]] for the related settings.

## Common mistakes to avoid

Common mistakes include leaving debug features enabled in production, trusting raw user input, binding HTML when plain text would be safer, and mixing sensitive logic into page views.

It is also worth treating server configuration as part of application security. A perfectly written page is not much help if the wrong files are publicly reachable.

*****

In the reference chapter, we will cover the [[gt commands]].
