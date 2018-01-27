The fundamental purpose of any PHP framework is to provide a mechanism for generating an HTTP response for an incoming HTTP request. Because this is such a common requirement, the [PHP Framework Interop Group][fig] have specified a "PHP standards recommendation" (PSR) to help define the expected contract between the components of a web framework. The PSR that defines the common interfaces for HTTP server request handlers is [PSR-15][psr-15].

Whilst the _framework_ code of PHP.Gt WebEngine is not expected to be used outside of WebEngine projects, it is still important to implement PSR-15 as it provides a common understanding of the request-response lifecycle.

As described in _[[Request-Response Lifecycle]]_, the entrypoint from the webserver is the `go.php` script. This simply instantiates a new `Lifecycle` object and calls the `start()` function.

## PSR-15 and the `Lifecycle` object

There are two interfaces defined in PSR-15: `MiddlewareInterface` and `RequestHandlerInterface`. The relationship between the two is that the `MiddlewareInterface` defines a `process` function that takes a `Request` and a `RequestHandlerInterface` object, and returns a `ResponseInterface`.

The `Lifecycle` object of WebEngine is responsible for creating the Request and Response by instantiating the required objects that bind the application together.

### `MiddlewareInterface` input/output

A `MiddlewareInterface` outputs the actual page response, but to do that its `process` function needs to be supplied with a `Request` and `RequestHandler`. 

In WebEngine, the `Lifecycle` class implements `MiddlewareInterface`, and the `Dispatcher` class implements `RequestHandlerInterface`.

+ Lifecycle (MiddlewareInterface)
    + ::process()
        + Request (ServerRequestInterface)
            + ServerInfo
            + Input
        + Dispatcher (RequestHandlerInterface)
            + Request

The `Lifecycle` class instantiates the objects required to handle the request, then passes the `Request` and `Dispatcher` objects to its `process` function.



[fig]: http://www.php-fig.org/
[psr-15]: https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-15-request-handlers.md