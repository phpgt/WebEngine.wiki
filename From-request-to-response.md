Any website or web application runs on the most basic and essential protocol of the Internet, [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol), and PHP.Gt aims to respect and build upon how the protocol is intended to be used, providing a set of optional tools for interfacing with the request coming from the user's browser, and building a response to be send back as a web page or other structured content.

Step 1: Browser makes a request
===========================
Once an HTTP request is made by the browser (by clicking a link to the website, or typing the URL), it is handed to a web server that will do one of two things: serve a static file such as an image (that requires no processing), or hand over the request to PHP.Gt in order to dispatch the relevant response.

If your application is being served by the in-built server, the entry point of code is the `Cli\Gatekeeper` which acts as the server's "router" script. The sole purpose of the Gatekeeper is to invoke the `serve` method on the `Gateway` object, which will make the decision between static/dynamic requests and serve as appropriate.

If your application is being served by a third party webserver such as Apache or nginx, it is the job of the webserver to detect static vs dynamic requests using the following simple rule:

> Static requests (to JavaScript, CSS, images or other binary assets) are indicated by having a file extension ("example.com/Script/lightbox.js", "example.com/Style/bootstrap.css", "example.com/Asset/Image/funny-cat.jpg", "example.com/Asset/Movie/rick-astley.avi", etc.), whereas dynamic requests (to web pages or rest-like services) have no file extension ("example.com/my-page", "example.com/admin/settings", "example.com/shop/fruit/cherries", etc.).

This rule means that production webservers can utilise caching or content delivery networks with minimal setup, and dynamic requests to the same URLs can be served differently depending on the type of request made.