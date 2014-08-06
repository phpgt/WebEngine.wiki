Any website or web application runs on the most basic and essential protocol of the Internet, [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol), and PHP.Gt aims to respect and build upon how the protocol is intended to be used, providing a set of optional tools for interfacing with the request coming from the user's browser, and building a response to be send back as a web page or other structured content.

In this chapter, we will walk through the whole request-response cycle, describing the decisions made throughout the process.

The request-response cycle
==========================

* [Step 1: Browser makes a request][step-1]
* [Step 2: The `Start` class instantiates][step-2]
* [Step 3: `Dispatcher::process()` called][step-3]

Step 1: Browser makes a request
-------------------------------
Once an HTTP request is made by the browser (by clicking a link to the website, or typing the URL), it is handed to a web server that will do one of two things: serve a static file such as an image (that requires no processing), or hand over the request to PHP.Gt in order to dispatch the relevant response within an application.

If your application is being served by the in-built server, the entry point of code is the `Cli\Gatekeeper` which acts as the server's "router" script. The sole purpose of the Gatekeeper is to invoke the `serve` method on the `Gateway` object, which will make the decision between static/dynamic requests and serve as appropriate.

If your application is being served by a third party webserver such as Apache or nginx, it is the job of the webserver to detect static vs dynamic requests using the following simple rule:

> Static requests (to JavaScript, CSS, images or other binary assets) are indicated by having a file extension like so:
* example.com/Script/lightbox.js
* example.com/Style/bootstrap.css
* example.com/Asset/Image/funny-cat.jpg
* example.com/Asset/Movie/inception.avi
>
> whereas dynamic requests (to web pages or rest-like services) have no file extension, like so:
* example.com/my-page
* example.com/user/52611/settings
* example.com/docs/from-request-to-response
* example.com/api/item/132/delete

This rule means that production webservers can utilise [caching](https://developers.google.com/speed/articles/caching) and [content delivery networks](https://en.wikipedia.org/wiki/Content_delivery_network) with minimal setup, and dynamic requests to the same URLs can be served differently depending on the type of request made.

For static requests, the webserver will respond with the contents of the file, and the request-response journey ends here. As for dynamic requests, this is just the start.

Step 2: The `Start` class instantiates
--------------------------------------

The `Start` class is the entry point for all applications and performs the following tasks in order:

1. Initialises the configuration handler to provide default configuration options that can be extended per application.
2. Checks the requested URI against the source file it represents on disk, fixing the case and redirecting when necessary. This makes URIs case-insensitive, but forces the browser to only have one point of access for each resource.
3. Standardises the requested URI against the application's configuration options (in [[config.ini]]), and redirecting when necessary. This makes the URIs structure respect a set of rules without enforcing the rules on the users of the application (for example, it would not be good usability for users to have to remember that URIs end in `.html`, or that they are camelCased or PascalCased).
4. Constructs the [[`Request`]], [[`Response`]], [[`ApiFactory`]] and [`DatabaseFactory`]] objects, which provide the main structure of applications.
5. Uses the [[`DispatcherFactory`]] to create either a [[`PageDispatcher`]] or [[`ApiDispatcher`]], depending on the type of request.
6. The `Dispatcher` created has its `process` method called, which will dispatch the response according to the type of request (either a Page or an API).

Step 3: `Dispatcher::process()` called
--------------------------------------
The `Dispatcher` is an [abstract class](http://php.net/manual/language.oop5.abstract.php) defining the required methods associated with processing the request and dispatching the response in the correct order, according to the type of request made. Currently there are two types of Dispatcher, the [[`PageDispatcher`]] and the [[`ApiDispatcher`]], which are instantiated by the [[`DispatcherFactory`]], which uses the [[`Request`]] object to determine the type of request being made.

A shared method across Dispatcher types is `process`, which is called directly from the `Start` class. This method calls the abstract methods `getPath`, `loadSource` and `createResponseContent`, which are implemented by the inheriting classes. 

* `getPath` - First, the path on disk of the source content needs to be located by providing the current request URI to this method.
* `loadSource` - Once the path is located, this method gets the serialised content which will either be a raw HTML string, or a concatenation or compilation of pre-processed file types (for example, returning the HTML source for a [[Markdown]] or [[HAML]] file).
* `createResponseContent` - With the source loaded, a [[ResponseContent]] is created which represents the ??mutatable?? object ??representing?? the response. For page responses, this will be a [[DOM Document]] and for API responses, this will be a [[Structured Data Object]]

[step-1]: #step-1-browser-makes-a-request
[step-2]: #step-2-the-go-class-instantiates
[step-3]: #step-3-dispatcherprocess-called