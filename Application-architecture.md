As you can see in the [Hello, World! tutorial](tut-hello-world), there really isn't that much required to get an application running in PHP.Gt.

A blank project
---------------
The only file required to make an application run is the **Go.php** file that sits in the empty web root of your directory. This file simply serves the purpose of loading the `Bootstrap.php` file within the PHP.Gt Framework directory. The reason we use `Go.php` instead of just pointing the webserver at the `Boostrap.php` file is so there is a clear public webroot that is **nested deeper in the directory structure than your code** or any PHP.Gt internals - this means that naughty people trying to get access to your code simply will not be able to, because the highest public directory they can see via HTTP is the public webroot with `Go.php`.

As a convention, we will use the `www` sub-directory of your application's directory as the public webroot (where your webserver points to), although there is nothing to say you have to use the name `www` (or the name `Go`, for that matter).

A blank project within PHP.Gt looks like this:

```
Application    # This is your application's directory.
 - www
   - Go.php
```

Recommended directory structure
-------------------------------
In development environments, it is recommended to use a single directory as your webroot, with all application directories as sub-directories within it. A logical place for this root directory would be within the Home directory (on Unix-based systems).

For example: the directory `/home/username/Webroot` (or `~/Webroot`) can be used as the 'base' directory for your PHP.Gt projects, and within that directory all your applications' directories and the PHP.Gt directory should be located.

```
~                # The home directory for current Unix user.
 - Webroot
   - Bookface
   - Cms
   - HelloWorld
   - PHP.Gt      # The PHP.Gt source goes here.
```

Initial files
-------------
Although the single `Go.php` file is all that is needed for PHP.Gt to perform a whole successful HTTP request-response lifecycle, the only thing that will happen is your application will serve a **404 error**, as there are no pages to view.

To create the first page within your application, you will need to create an HTML file and place it inside the `PageView` directory within your application's directory structure.

> PageView files are simply HTML files that strictly contain no PHP code. Their contents are used to build DOM objects that are passed to your code for manipulation. This enforces a strict separation of concerns and helps agile development.

URL structure
-------------
When requesting URLs to your application, PHP.Gt enforces **files are served, not directories**. Requesting a directory name in the URL uses the following convention to serve a file:

* Attempts to serve the `Index.html` PageView within the requested directory.
* Attempts to serve the file of that name within the current directory.
* Ensures the case in the URL matches the case of the files/directories requested.

Having one - and only one - point of entry for each PageView is a strict design decision in PHP.Gt. Therefore, requesting `http://example.com/` is **301 redirected** to `http://example.com/Index.html`, and `http://example.com/Directory` is 301 redirected to either `http://example.com/Directory/Index.html` or `http://example.com/Directory.html` (whichever one exists).

The strict rules on URL structure is difficult for visitors of your application to remember, and we don't expect people to remember that the "i" of "Index.html" is upper-case, so PHP.Gt will do its best in fixing URLs while respecting the original URL by 301 redirecting.

So when you've made the next best app online, don't worry about having to tell people the exact URL. Here's a couple of examples of common URLs that would be useful to type lower-case and without file extensions:

* `http://example.com/contact` -> `http://example.com/Contact.html`
* `http://example.com/shop/specialoffers` -> `http://example.com/Shop/SpecialOffers/Index.html`

PageView
--------
PageView files are simply HTML files that strictly contain no PHP code. Their contents are used to build DOM objects that are passed to your code for manipulation. This enforces a strict separation of concerns and helps agile development.

For example, let's use the following valid HTML file as our `Index.html`, to see how it can be interacted with in PHP:

`Index.html`:
```html
<!doctype html>
<h1>A simple example</h1>
<p>This is a quick example to show the <span id="word">basic</span> functionality of PHP.Gt
```

Accessing the above page 