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