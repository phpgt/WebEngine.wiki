WebEngine can serve structured responses as well as HTML pages. That means one application can provide normal pages for the browser and API endpoints for background requests or other consumers.

## HTML pages vs API endpoints

The important difference is not that the application has changed, but that the response type has changed. HTML routes build a document for the browser. API routes build structured data, usually JSON.

WebEngine keeps those routes within the same overall routing model, so the project does not need a completely different way of thinking about requests just because one endpoint returns data instead of a page.

Compare API logic to page logic:

```php
use GT\Json\Schema\JSONDocument;

function go(JSONDocument $document):void {
	$document->set("name.first", "Ada");
	$document->set("name.last", "Lovelace");
}
```

You can build an API response entirely in PHP using `JSONDocument`. A separate schema file is optional.

## Validating requests and responses

When you want to check the shape of your API data, place a JSON Schema file beside the endpoint. For example, `api/users.php` can have a matching `api/users.schema.json` file.

WebEngine checks requests before your endpoint logic runs, and checks responses before sending them to the client. You can define rules for individual HTTP methods, share rules across methods, and give error responses their own schema.

See [[API schema validation]] for a complete example, configuration options and guidance on handling validation errors.

## What API logic looks like

API logic feels very similar to page logic. It still receives the request, can still use the same service container, and can still call the same application classes.

The main difference is the view model. HTML responses work with an `HTMLDocument`. API responses usually work with a `JSONDocument`, which is part of the JSON package documented at https://www.php.gt/docs/Json/Home/.

## Returning API errors

Call `JSONDocument::error()` when an API request cannot be processed. The first argument is the error message and the optional second argument is the HTTP status code, which defaults to `400 Bad Request`.

```php
use GT\Input\Input;
use GT\Json\Schema\JSONDocument;

function go(JSONDocument $document, Input $input):void {
	$name = $input->getString("name");
	if(!$name) {
		$document->error("Must include a name", 400);
	}

	// This is only reached when no error has been returned.
	$document->set("message", "Hello, $name!");
}
```

This returns the following body with an HTTP status of `400`:

```json
{
	"error": "Must include a name"
}
```

Calling `error()` immediately streams and finishes the API response, interrupting the rest of the endpoint logic. There is no need to add a `return` statement or configure an error callback in application code; WebEngine configures the `JSONDocument` error callback as part of dispatching the request.

For many page interactions, there is no need to build a separate API endpoint at all. A server-rendered HTML application can still achieve a more fluid browser experience without switching every background interaction to a JSON API. That topic comes later in [[fluid user experience]].

*****

Next up, let's learn about how WebEngine handles [[configuration]].
