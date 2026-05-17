Understanding the request-response lifecycle makes the rest of WebEngine easier to reason about. Once we know where the request starts, where our code runs, and how the response is produced, later features such as routing, page logic, sessions, and binding fit into place much more naturally.

## From Request to Response

Every request begins with the web server. If the browser asks for a real static file in `www/`, the server can return it directly. If the request is for a WebEngine page, the request is handed to `go.php`, which is the entry point to the framework.

`go.php` performs a few early jobs:

1. it checks whether a static file should be returned directly
2. it loads Composer's autoloader
3. it loads configuration
4. it creates the `Application` object and starts the request lifecycle

From there, WebEngine builds the request object, protects the request-related globals, sets up sessions, creates the router, creates the dispatcher, and then asks the dispatcher to generate a response.

The dispatcher matches the request to the relevant page view and page logic files, executes the logic in the expected order, and finally streams the resulting view model to the response body. In an HTML page that usually means an `HTMLDocument`. In an API response it may instead be a `JSONDocument`.

## Where application code runs

Your application code mainly enters the lifecycle once routing has discovered the relevant page files. The matching page logic file is where WebEngine looks for handlers such as `go_before`, `do_*`, `go`, and `go_after`.

By the time those handlers run, the important request-related services are already available. That includes input handling, sessions, configuration, and the view model itself. Those services are supplied through the service container, so page logic can stay light and ask only for what it needs.

In practice that means page logic should mainly coordinate the request:

- read the relevant input
- call application classes
- bind data into the document
- redirect or set response state where needed

Anything heavier than that usually belongs in an application class rather than in the page entry point itself.

## How Errors Fit Into the Lifecycle

If something goes wrong while the request is being handled, WebEngine catches the throwable, logs it, and attempts to render the appropriate error response. In development that usually means more detail is available. In production the response should be simpler and safer.

The framework can also look for application error pages, so error output can match the rest of the site rather than falling back to plain text or a default PHP error screen. The details of that are covered later in [[Errors and logging]].

*****

Now we've covered the page lifecycle, let's move on to [[file-based routing]].
