A Page View is a static HTML file that makes up the final rendered page and acts to fully separate the application's presentation from its logic. A Page View that exists at  "page/index.html" can be made dynamic by adding a [[Page Logic]] file at "page/index.php".

Page Views are loaded via the automatic router, according to the requested URI. [Learn more about URIs](URIs).

> There is another type of view/logic that shares the same concepts: [[API Webservices]] also have API View and API Logic files.

Index files
-----------

The structure of [WebEngine application URIs](URIs) is that the path does not include an extension. This is sometimes referred to as directory-style URIs. This allows for page views to be stored within single files, or nested in directories. 

Like in most systems, requesting a directory will serve the index within that directory. Because of this, the developer must be careful to not create clashing files and directories: A request to `/contact` will fail if there is a `page/contact.html` **and** a `page/contact/index.html` file present at the same time -- which one should the router choose?

Don't Repeat Yourself
---------------------

// Headers and footers - why are they special to other template techniques - benefits of having site-wide header and footers.

// Custom components ([[DOM templates]])

Dynamic views
-------------

// Views and URLs for dynamic content.

// /page/shop/{category}/{item}.html - how to reference the named dynamic variables "category" and "item".

[router]: https://github.com/PhpGt/WebEngine/blob/master/src/Route/Router.php