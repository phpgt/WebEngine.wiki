PHP.Gt handles and interprets all URL requests to directories and html/json/xml files. These directories and files may represent directory structures within your application, but do not directly map to the public web root directory.

## Public web root
The only directory that can be accessed directly via HTTP is the `www` directory within an application's directory structure. A newly created empty project will only have one file within this directory - the `Go.php` script that begins PHP.Gt's bootstrapping process. As the application grows, PHP.Gt can create copies or compiled versions of static files to be served over HTTP, but you should never put files directly into the www directory - they will be deleted.

If a file is requested in the URL that isn't html, json or xml, the webserver will attempt to serve the static file from the www directory, using www as the root directory. For example, a request to http://example.com/Asset/Img/SillyCat.jpg will actually request the file in the path `ApplicationRoot/www/Asset/Img/SillyCat.jpg`.

For application security, the `Asset` directory (along with some others) are originally stored as sub-directories of the application root. This means that the directories and files within the www directory are always copies of originals. The benefit of this is that files can be pre-processed before being publicly accessible, and the webserver will never be able to get access to the original files (which may contain intellectual property, for example).

A good example of how this can be used for hiding intellectual property is the way PHP.Gt handles JavaScript. JavaScript files are stored within the `Script` directory within the application root, but are treated as if they exist from the public webroot even when including in HTML; for example, a script with the physical location of `ApplicationRoot/Script/Main.js` will be included in HTML like this: `<script src="/Main.js"></script>`. This is useful because the original script can be pre-processed by PHP.Gt, by compiling, minifying and obfuscating, into a human-unreadable script. The original script will be left unchanged and editable by the developer, but will never be visible over HTTP so therefore are - to an extent - protected against copying.

All html, json and xml files and directory requests will never exist in the public webroot, and will be served by PHP.Gt after being handled by the webserver to be processed through the Go.php file.

## Unique URLs
Within a PHP.Gt application, all URLs are treated like UNIX file paths. The paths are strictly unique, meaning that any request can only be accessed from a single URL. URLs are also strictly case-sensitive. On top of these rules, directories are never served by PHP.Gt - a file with an extension must always be requested.

Having totally unambiguous URLs comes with plenty of benefits, but can easily cause confusion to end-users. It shouldn't be expected of end users to have to correctly case a URL and remember the file extension every time, so before PHP.Gt completes the request, some helpful **301 redirections** are dispatched.

* If a request is to a directory, if an `Index.html` file exists within the directory, the client is 301 redirected.
* If a request is to a directory and an `Index.html` file doesn't exist within the directory, if a `.html` file of the directory name exists, the client is 301 redirected.
* If a requested file or directory is made to the wrong case, the case is automatically fixed and the client is 301 redirected.

Some common examples of how this can be useful:

```
Request                  | 301 redirection
-------------------------------------------------------------------
www.example.com          | www.example.com/Index.html
www.example.com/contact  | www.example.com/Contact.html
www.example.com/gallery  | www.example.com/Gallery/Index.html
```

The strict rules governing the URL structure are still maintained using 301 redirections, but the end-users don't need to be aware of them, and search engines will still observe the rules as being present.

## Webservice reequests
