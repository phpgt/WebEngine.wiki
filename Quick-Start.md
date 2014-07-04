You can get up and running with local PHP.Gt development very quickly by using the automatic installer and built-in webserver. By using the [[Cloud Console]] you can create deploys that are automatically tested and publically hosted for you. Let's get started as quickly as possible.

***

Getting PHP.Gt
==============
Before you create your first PHP.Gt application, you need to install [`cli-phpgt`](http://github.com/BrightFlair/cli-phpgt) or [`gui-phpgt`](http://github.com/BrightFlair/gui-phpgt), which automate the creation of new projects, serve your applications locally and deploy to live servers, through a simple command-line or graphical user interface.

To install the CLI or GUI PHP.Gt application, paste the following line into your terminal. The script explains what it's doing and pauses before it does it. 

```
curl -sS http://php.gt/install | php
```

If you prefer to install PHP.Gt per-project, use [Composer](http://getcomposer.org) to add PHP.Gt as a dependency to your applications, and set the composer autoloader to load your application's namespace from the project `src/` directory:

```json
{
	"require": { "brightflair/php.gt": "2.*" },	
	"autoload": { "psr-4": { "YOUR_APP_NAMESPACE\\": "./src/" } }
}
```

The bare essentials
===================

Serving your application
------------------------
Once you've created a directory for your new project, a webserver is required to view the project in a web browser. You can use any webserver of your preference, as described in the _[[Serving your application]]_ chapter, but to keep things simple during development, PHP.Gt has a built-in webserver to get you going. 

If you've created your project with the command `phpgt create MySite`, you'll be able to serve the application with: 
```
phpgt serve MySite
```
(and stop serving by pressing Ctrl+C). If you're using the GUI, click the play button next to the project's name in the list.

Alternatively, you can run the PHP.Gt inbuilt webserver manually:

```
# From your project's root directory:
vendor/PHP.Gt/bin/gtserver
```

Now you've got a webserver running, you can navigate to http://localhost:8080 (or alternative port if you've used the `--port` flag) and you will see your new project's homepage.


Pages within your application
-----------------------------
Pages that your application's users will see are called PageViews, and are rendered as HTML in the browser. The simplest way to create a PageView is to create the file `src/Page/View/Test.html` and type out a basic HTML page, like this:

```html
<!doctype html>
<head>
	<meta charset="utf-8" />
	<title>Test Page</title>
</head>
<body>
	<h1>This is a test page</h1>
	<p>It looks and behaves like normal static HTML.</p>
</body>
</html>
```

You can now view the page by navigating to http://localhost:8080/test

![PHP.Gt test page](http://i.imgur.com/pqo8iBW.png)

Nothing too fancy just yet...

The same page output can be rendered by using **`src/Page/View/Test.md`** instead of an HTML file, like so:

```markdown
This is a test page
===================

It looks and behaves like normal static HTML.
```

The above snippet is Markdown syntax.

You can write Page Views that are rendered as HTML in the browser in the following pre-processors:

* [Markdown](http://daringfireball.net/projects/markdown/) 
* [Haml](http://haml.info/)
* [jade](http://jade-lang.com/)
* [Slim](http://slim-lang.com/)


Making pages dynamic
--------------------
PHP that runs in the context of a page is called PageCode. To manipulate the above example HTML using the [DOM API](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model), create your PHP script in `src/Page/Code/Test.php`, and add some code to its `go` function:

```php
<?php
namespace MySite\Page\Code;
class Test extends PageCode {

public function go() {
	// Modify the heading text.
	$this->dom["h1"]->textContent .= " (added from PHP)";

	// Add a new paragraph, showing the current time.
	$this->dom["body"]->appendChild(
		$this->dom->createElement("p", date("H:i:s"))
	);
}

}#
```

Refreshing the page will display something like this:

![Dynamic test page with PHP.Gt](http://i.imgur.com/Fm7Zhs8.png)


Taking things further
=====================
The above examples are very trivial and are only the tip of the iceberg of what's possible, but hopefully give you a taste of what developing in PHP.Gt feels like.

It would be a good idea to now follow through the tutorials, which are each aimed to demonstrate one particular aspect of development within PHP.Gt.

* The [_Hello, World!_ tutorial](hello-world-tutorial) given an in-depth demonstration on how to construct PageViews.
* The [_Hello, You!_ tutorial](hello-you-tutorial) shows how to add interactivity to a simple page, through PageCode.
* The [_Todo list_ tutorial](todo-list-tutorial) demonstrates how to use simple database queries to add persistence.
* The [_Address book_ tutorial](address-book-tutorial) is a non-trivial application, developed from start to finish, demonstrating most aspects of developing a typical database-driven application.