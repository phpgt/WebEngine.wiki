- Explain that understanding the lifecycle makes later features easier to reason about.
- Frame this as the mental model for all later chapters.

## From Request to Response

- Walk through WebEngine's `go.php`: static file detection and bootstrap, then on to building the Application object, with config loading, request creation, routing, dispatch, rendering, and output.
- Keep the explanation tied to developer-observable behaviour.

## Where application code runs

- Explain when page logic is discovered and executed.
- Explain where services, sessions, input, and view binding enter the flow.
- Explain that page logic should be kept purposefully thin and lightweight, passing off to plain PHP classes whenever possible.

## How Errors Fit Into the Lifecycle

- Explain high-level error handling and error page rendering. Link to [[error handling]] for more information.

*****

Now we've covered the page lifecycle, let's move on to [[file-based routing]].
