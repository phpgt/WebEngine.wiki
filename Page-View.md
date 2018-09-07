A Page View is a static HTML file that makes up the final rendered page and acts to fully separate the application's presentation from its logic. A Page View that exists at  "page/index.html" can be made dynamic by adding a [[Page Logic]] file at "page/index.php".

Page Views are loaded via the automatic router, according to the requested URI. [Learn more about URIs](URIs).

> [[API Webservices]] also have API View and API Logic files that share the same concepts as pages.

Index files
-----------

The structure of [WebEngine application URIs](URIs) is that the path does not include an extension. This is sometimes referred to as directory-style URIs. This allows for page views to be stored within single files, or nested in directories. 

Like in most systems, requesting a directory will serve the index within that directory. Because of this, the developer must be careful to not create clashing files and directories: A request to `/contact` will fail if there is a `page/contact.html` **and** a `page/contact/index.html` file present at the same time -- which one should the router choose?

Don't Repeat Yourself
---------------------

In all software systems, "Don't Repeat Yourself" (DRY) is a principal that reduces code repetition by promoting the reuse of code using techniques such as object oriented programming.

PHP is a language that supports object oriented programming, and with modern tools, [[Client side assets]] such as JavaScript and CSS can be compiled with the benefits of object oriented programming too.

HTML however is often left behind when it comes to reusing code or creating templates. There are upcoming standards for handling [W3C custom elements][w3c-custom-elements] and [W3C template elements][w3c-template-elements] which can be used, but WebEngine offers support for simple server-side templating and Page View reuse.

### Custom components

Page view HTML files exist within the `page/` project directory. The view files map directly to the URI of an incoming request, but there is a special directory that can be used to store custom components on the server. The `page/_component` directory can contain HTML files for each reusable HTML component in your application, which can then be added to other Page Views by using a custom HTML tag, `<like-this>`, as described in the [[custom HTML components]] section.

### Headers and footers

The use of header and footer view files is a special templating technique and provide project-wide header and footer templates.

Any HTML content that is stored within `page/_header.html` and `page/_footer.html` is prefixed/suffixed to the page response, for every page that is requested at the same-or-lower directory level of the header/footer file.

#### Overriding headers and footers in directories

It is possible to override the header and/or footer for nested directories by placing another header/footer file in a lower directory, such as `page/admin/_header.html`. In this example, all page requests to `/admin` and deeper (such as `/admin/settings`, `/admin/users`) will have the new header applied.

#### Disabling headers and footers per file

It is beneficial to have the same consistent header and footer throughout your application wherever possible, but certain pages may need the header/footer removing, so that they can specify their own.

This is done on a per-file basis by inserting an HTML comment as the first line of the file. There are three comments to use:

+ `<!--no-header-->` - Disable loading the `_header.html` file.
+ `<!--no-header-footer-->` - Disable loading both the `_header.html` and `_footer.html` files.
+ `<!--no-footer-->` - Disable loading the `_footer.html` file.

Dynamic views
-------------

When building real-world applications, having a single Page View for every single requested URI would be infeasible. For example, in an ecommerce store, the URIs `/shop/category/books` and `/shop/category/music` would likely want to share the same page view.

Dynamic views are made possible by prefixing the filename of the view file with an `@` symbol, for example: `/page/shop/category/@category.html`. This makes requests to any URI under the `/shop/category/` directory render using the same page view, and it is possible to get the name of the requested category in Page Logic using the `dynamicPath` Logic property. 

Dynamic views are explained in more depth in the [[URIs]] page.

[router]: https://github.com/PhpGt/WebEngine/blob/master/src/Route/Router.php
[w3c-custom-elements]: https://html.spec.whatwg.org/multipage/custom-elements.html#custom-elements
[w3c-template-elements]: https://html.spec.whatwg.org/multipage/scripting.html#the-template-element