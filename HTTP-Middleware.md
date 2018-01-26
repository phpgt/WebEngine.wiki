The fundamental purpose of any PHP framework is to provide a mechanism for generating an HTTP response for an incoming HTTP request. Because this is such a common requirement, the [PHP Framework Interop Group][fig] have specified a "PHP standards recommendation" (PSR) to help define the expected contract between the components of a web framework. The PSR that defines the common interfaces for HTTP server request handlers is [PSR-15][psr-15].

Whilst the _framework_ code of PHP.Gt WebEngine is not expected to be used outside of WebEngine projects, it is still important to implement PSR-15 as it provides a common understanding of the request-response lifecycle.

As described in _[[Request-Response Lifecycle]]_, the entrypoint from the webserver is the go.php script. This simply instantiates a new `Lifecycle` object and calls the `start()` method.

[fig]: http://www.php-fig.org/
[psr-15]: https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-15-request-handlers.md