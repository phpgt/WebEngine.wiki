WebEngine can serve structured responses as well as HTML pages. That means one application can provide normal pages for the browser and API endpoints for background requests or other consumers.

## HTML pages vs API endpoints

The important difference is not that the application has changed, but that the response type has changed. HTML routes build a document for the browser. API routes build structured data, usually JSON.

WebEngine keeps those routes within the same overall routing model, so the project does not need a completely different way of thinking about requests just because one endpoint returns data instead of a page.

## What API logic looks like

API logic feels very similar to page logic. It still receives the request, can still use the same service container, and can still call the same application classes.

The main difference is the view model. HTML responses work with an `HTMLDocument`. API responses usually work with a `JSONDocument`, which is part of the JSON package documented at https://www.php.gt/docs/Json/Home/.

For many page interactions, there is no need to build a separate API endpoint at all. A server-rendered HTML application can still achieve a more fluid browser experience without switching every background interaction to a JSON API. That topic comes later in [[fluid user experience]].

*****

Next up, let's learn about how WebEngine handles [[configuration]].
