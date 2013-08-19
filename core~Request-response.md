When coding in an abstracted environment, it is important to understand what is going on behind the scenes and how and why certain decisions have been made.

In this chapter, a whole page lifecycle will be described to help familiarise you, the developer, with the internal plumbing of PHP.Gt.

> It is important to have a deeper understanding of the tools you are using. PHP.Gt is built upon [PHP: Hypertext Processor](http://www.php.net/manual/en/index.php), which runs on the [HyperText Transfer Protocol](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol).

A typical page request-response can be broken down into 10 steps within PHP.Gt:

## 1. A request is made to a URL.
This should go without saying: PHP.Gt will remain dormant on the server until a visitor to a page actually starts the request. As soon as a request is made, it is caught by the webserver to handle.

If the webserver is set up correctly, requests to directories, html files, json files and xml files should be caught by the regular expression. All requests to other file types can be handled solely by the webserver, allowing for caching and compression of static files such as JavaScript, Cascading Style Sheets, images, etc.

## 2. The webserver passes the request to PHP.Gt.
The rewrite rule on the webserver passes the request straight to the `Go.php` script within the application's public web root. This script only has one purpose: to load PHP.Gt's `Bootstrap.php` file, ready for handling by the framework itself.

## 3. The request is bootstrapped, then `Gt` is created.
Within `Bootstrap.php`, all named constants are declared and all source files are loaded (but not used yet). An array called `$toLoad` is created, which contains two indices: "Required" and "Optional". These two indices are both arrays, acting as key-value-pairs to each file's description and path.

After the arrays are created, the required and optional file lists are iterated over and loaded in turn. If a required file is not found, PHP.Gt will not continue.

Once all files are loaded, the `Gt` class is instantiated - the entry point to the object oriented framework. From here on, all code is object oriented.

## 4. Application configuration files loaded, `Request` and `Response` objects created.
The point in `Gt` is to act as the entry point for the object oriented codebase. Firstly, the three configuration classes are loaded - App, Database and Security - a `Request` and a `Response` object are created, and finally the `Dispatcher` is created to create all required objects and call methods in the correct order.

The first step out of the Gt class is into the Request...

## 5. URL is parsed, `PageCode` objects are created.
Within `Request.php`, the requested URL is parsed, and depending on what type of request it is (json, xml or html), webservices are handled or `PageCode` classes are loaded ready for their invoking within the Dispatcher.

## 6. PageView is buffered.
Within `Response.php`, the PageView files relating to the current request are buffered. PHP's output buffer is used to store the actual HTML data read from the files. It is within the `Dispatcher` that the `Dom` is actually used to parse the HTML and begin manipulating it.

## 8. www directory is populated.
Within `Dispatcher.php`, potential webservice calls are handled as the first task, but under normal page requests, the query string is tidied up before instantiating all required classes and dispatching methods in the correct order.

One of the most important tasks within the Dispatcher is to create the `FileOrganiser` object, where all required files are copied into the public webroot (www) directory. Without this step, the webserver wouldn't be able to serve any JavaScript, Cascading Style Sheets, images or files.

Another key step at this stage is creating the `ClientSideCompiler` object, which in production environments is used to compile and minify JavaScript and Cascading Style Sheet files. Not only does the compilation and minification help obfuscate your code, but vastly increases the speed of your website or application.

## 9. Go methods are dispatched.
All `PageCode` objects can now receive the all important `go()` call. The `go` method is where all your application code starts, but needs to be called by the dispatcher lastly so it can receive all the vital objects as parameters.

Parameters passed to the `go` method are the `ApiWrapper`, `Dom`, `TemplateWrapper` and `ToolWrapper` objects, used to interact with the fundamental mechanisms within PHP.Gt.

## 10. Output buffer is flushed to the browser.
After all objects have completed their method calls, the `Dom` (which may have changed significantly since its first creation) can be flushed, which causes the response to be sent back to the web browser by the webserver.

At this point, PHP.Gt completes its page lifecycle and awaits the next request from the webserver.

*****

[Next page - Example Application](core~Example-application)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)