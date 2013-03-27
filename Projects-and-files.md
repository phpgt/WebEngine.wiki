> This page's content seems better explained in the following [Application Architecture](application-architecture) page, and should really be more about how to set up a new project and what files can go where. **Needs re-writing**.

Once PHP.Gt has been installed on a workstation, applications can be created within sibling directories to the PHP.Gt directory. The only required file is `Go.php`, which simply loads the PHP.Gt bootstrap file.

```
- Webroot
- - PHP.Gt
- - - # Framework Files
- - YourApplication
- - - www
- - - - Go.php
```

The contents of `Go.php` is a single line of PHP code that loads PHP.Gt, at which point the request is handed over to the framework and your application comes to life.

Contents of `Go.php`:
```php
<?php
require("../../PHP.Gt/Framework/Bootstrap.php");
?>
```

If you wish to place PHP.Gt's somewhere that is not a sibling directory to the application's, you will need to change the path to the Bootstrap file here.

Note that forward slashes are used in the path - this is completely compatible with all operating systems, including Microsoft Windows (that uses backslashes as the directory separator). All operating systems understand file paths that use forward slashes, and the varying directory separator is only an issue on paths that are _provided by_ the operating system.

## Application directory structure
Accessing your application in a web browser now will display a 404 error page, because there are no PageViews in the application. To get a first page to display, Index.html needs placing in the PageView directory, at which point you have a basic single page static website. To learn more about creating a basic application, read the [Hello, World!](tut-hello-world) and [Hello, You!](tut-hello-you) tutorials.

Below is a representation of the directory structure applications can have. Note that all directories are optional (apart from PageView, if you require anything more than a 404 page).

```
ApplicationRoot
- Api          # PHP code that wraps data IO.
- Cache        # Created automatically when cached content is saved.
- Class        # Application-defined class sourcecode.
- Datagbase    # SQL files, including database methods and deployment scripts.
- PageCode     # PHP code that runs in context of each URL request.
- PageTool     # PHP code that is shared over your application(s).
- PageView     # HTML files representing each URL request.
- Script       # JS files for clientside scripting.
- Style        # CSS or SCSS files for clientside styling.
- Test         # PHPUnit tests.
```

***

[Next page - Application architecture](application-architecture)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)