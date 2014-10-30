Any website or web application runs on the most basic and essential protocol of the Internet, [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol), and this protocol is to be respected and built upon, providing the developer (you) a set of optional tools for interfacing the request coming from the user's browser with the response to be sent back as a web page or other structured content.

In this chapter, we will walk through the whole request-response cycle, describing the decisions made throughout the process.

The request-response cycle
==========================

* [Step 1: Browser makes a request][step-1]
* [Step 2: The `Start` class instantiates][step-2]
* [Step 3: `Dispatcher`][step-3]
* [Step 4: `Logic` classes called][step-4]
* [Step 5: Static file organisation][step-5]
* [Step 6: `ResponseContent::flush()`][step-6]

Step 1: Browser makes a request
-------------------------------
Once an HTTP request is made by the browser (by clicking a link to the website, or typing the URL), it is handed to a web server that will do one of two things: serve a static file such as an image (that requires no processing), or hand over the request to PHP.Gt in order to dispatch the relevant response within an application.

If your application is being served by the in-built server, the entry point of code is the `Cli\Gatekeeper` which acts as the server's "router" script. The sole purpose of the Gatekeeper is to invoke the `serve` method on the `Gateway` object, which will make the decision between static/dynamic requests and serve appropriately.

If your application is being served by a third party webserver such as Apache or nginx, it is the job of the webserver to detect static vs. dynamic requests using the following simple rule:

> If the requested file exists in the document root, serve it.
>
> If the requested file does not exist in the document root, pass the request to PHP.Gt.

This rule means that production webservers can utilise [caching](https://developers.google.com/speed/articles/caching) and [content delivery networks](https://en.wikipedia.org/wiki/Content_delivery_network) with minimal setup, and dynamic requests to the same URLs can be served differently depending on the type of request made.

For static requests, the webserver will respond with the contents of the file, and the request-response journey ends here. As for dynamic requests, this is just the start.

Step 2: The `Start` class instantiates
--------------------------------------

The `Start` class is the entry point for all applications and performs the following tasks in order:

1. Initialises the configuration handler to provide default configuration options that can be extended per application.
2. Checks the requested URI against the source file it represents on disk, fixing the case and redirecting when necessary. This makes URIs case-insensitive, but forces the browser to only have one point of access for each resource.
3. Standardises the requested URI against the application's configuration options (in [[config.ini]]), and redirecting when necessary. This makes the URIs structure respect a set of rules without enforcing the rules on the users of the application (it would not be good usability for users to have to remember that URIs end in `.html`, or that they are camelCased or PascalCased, for example).
4. Constructs the [[Request]], [[Response]], [[ApiFactory]] and [[DatabaseFactory]] objects, which provide the main structure of applications.
5. Uses the [[DispatcherFactory]] to create either a [[PageDispatcher]] or [[ApiDispatcher]], depending on the type of request.
6. The `Dispatcher` created has its `process` method called, which will dispatch the response according to the type of request (either a Page or an API).

Step 3: `Dispatcher`
--------------------
The `Dispatcher` is an [abstract class](http://php.net/manual/language.oop5.abstract.php) defining the required methods associated with processing the request and dispatching the response in the correct order, according to the type of request made. Currently there are two types of Dispatcher, the [[PageDispatcher]] and the [[ApiDispatcher]], which are instantiated by the [[DispatcherFactory]], which uses the [[Request]] object to determine the type of request being made.

A shared method across Dispatcher types is `process`, which is called directly from the `Start` class. This method calls the abstract methods `getPath`, `loadSource` and `createResponseContent`, which are implemented by the inheriting classes.

* `getPath` - First, the path on disk of the source content needs to be located by providing the current request URI to this method.
* `loadSource` - Once the path is located, this method gets the serialised content which will either be a raw HTML string, or a concatenation or compilation of pre-processed file types (for example, returning the HTML source for a [[Markdown]] or [[HAML]] file).
* `createResponseContent` - With the source loaded, a [[ResponseContent]] is created which represents the ??mutatable?? object ??representing?? the response. For page responses, this will be a [[DOM Document]] and for API responses, this will be a [[Structured Data Object]]
* `LogicFactory::create` - > TODO
* `Logic` objects `go()` - > TODO
* `Manifest` and `FileOrganiser` objects for static files - > TODO
* `ResponseContent::flush()` - > TODO

Step 4: `Logic` classes called
------------------------------

> **TODO...**

Step 5: Static file organisation
--------------------------------
The `Manifest` and `FileOrganiser` classes are used to organise static files (files that are available on the client-side, that are not dynamically rendered by PHP, such as JavaScript, Stylesheets and images).

### The `Manifest`

The `Manifest` is used to represent the current page's static file requirements, as laid out in the html head section. Each head across the application that has a different combination of static resources is handled individually, identified by a fingerprint. This allows pre-processed files such as SCSS Stylesheets to be compiled once, without interfering with any other pages' pre-processed files.

### The `FileOrganiser`

There are two jobs the `FileOrganiser` accomplishes: firstly to copy and compile the `Manifest`'s requirements, and secondly to copy the other static files into the www directory when required.

To learn more about the logical flow used by the `Manifest` and `FileOrganiser` classes, see the [[static file fingerprinting]] page.

Step 6: `ResponseContent::flush()`
----------------------------------

> **TODO...**

[step-1]: #step-1-browser-makes-a-request
[step-2]: #step-2-the-start-class-instantiates
[step-3]: #step-3-dispatcher
[step-4]: #step-4-logic-classes-called
[step-5]: #step-5-static-file-organisation
[step-6]: #step-6-responsecontentflush