Get up and running very quickly using the automatic installer and built-in webserver. Let's get started as quickly as possible.

***

Automatic installation.
=======================

The quickest way of getting started is to run the following self-installer script by pasting it into your terminal:

```
```

Installing from a blueprint.
============================

Composer is used to manage dependencies, and can also be used to create new projects from a blueprint. With Composer installed on your system, start a new project with a blueprint to get you started:

```
# The simplest bare-bones project possible:
composer create-project phpgt/blueprint-hello-world my-project

# A three page site (home / about us / contact)
composer create-project phpgt/blueprint-brochure my-project
```

For more information regarding creating and installing projects, read the [installation guide](installation).

The bare essentials.
====================

Separation of concerns.
-----------------------
Developing in the PHP.Gt web engine means your source code respects the technologies that it relies on, through a strong separation of concerns. Each page's markup, each page's code, each database query, and each webservice is stored in its own appropriate file, simplifying the codebase of complex projects and exploiting the technical expertise of the developers working on them.

Structuring applications in this way makes collaboration more effective. Designers can work on their HTML and CSS, Database administrators can work on their SQL, and developers can work on their PHP, without coupling their coding style onto the other areas of the codebase.

[Learn more about laying out your project](project-layout).

Serving your application.
-------------------------
All websites and web applications require a webserver to respond to the requests. You can use any webserver of your preference, as described in the _[[Serving your application]]_ chapter, but to keep things simple during development, **use the built-in webserver to get going fast**. No need to install rewrite rules, and no need to change your current computer setup. The built-in server will not have any impact on any current server setup, such as MAMP, nginx, etc.

If you have created your project using Composer, serve the application with: `vendor/bin/gt-serve`.

If you've created your project with the command `gt-create MySite`, you'll be able to serve the application with: `gt-serve MySite` (and stop serving by pressing Ctrl+C).

Now you've got a webserver running, you can navigate to http://localhost:8080 (or alternative port if you've used the `--port` flag, or defined a different port in the config file) in your browser and you will see your new project's homepage.

Pages within your application.
------------------------------
Page content that your application's users will see is called a **Page View**, and are rendered as HTML in the browser. The simplest way to create a Page View is to create the file `src/page/test.html` and type out a basic HTML page. You will then be able to view the page by navigating to http://localhost:8080/test .

The same page output can be rendered by using **`src/page/test.md`** instead of an HTML source file. You can write Page Views that are rendered as HTML in the browser using the following pre-processors:

* [Markdown](http://daringfireball.net/projects/markdown/).
* [Haml](http://haml.info/).
* [jade](http://jade-lang.com/).
* [Slim](http://slim-lang.com/).

You can learn about Page Views in detail by following the [_Hello, World!_ tutorial](hello-world-tutorial).

Making pages dynamic.
---------------------
PHP that runs in the context of a page is called **Page Logic**. To manipulate the test.html Page View on the server, create a PHP script in `src/page/test.php`, and add some code to its `go` function that manipulates the [DOM API](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model).

The [_Hello, You!_ tutorial](hello-you-tutorial) gives an introduction to using Page Logic to make pages interactive.

The next step is to start using a data source to add persistent storage. A quick but complete example is shown in the [_TODO list_ tutorial](todo-list-tutorial).

Where you go from here is up to you.

Taking things further.
======================
When you've found your feet with the simplistic tutorials, it's advised to read through the multiple parts of the [_Collaboration Tool_ tutorial](Collaboration-Tool-tutorial), which starts with a blank canvas and produces a fully polished, production ready application for collaborating on lists and documents.

To take an in-depth crash course, read through the _User guide_, starting with [[From request to response]]. The user guide is designed to explain the behind-the-scenes decisions for what runs your applications and is laid out in a semi-chronological structure to help ease understanding.

The _Class reference_ is auto-generated from the PHPDoc block comments throughout the source, and is intended as full internal reference material.

Get support.
------------
Use [Stack Overflow](http://stackoverflow.com/questions/tagged/phpgt-webengine) to get help with technical issues. Tag your question with `phpgt-webengine`, and a developer will answer as quick as possible.

If your question is specific to a part of the web engine, please use the appropriate tag:

+ [PHP.Gt DOM](http://stackoverflow.com/questions/tagged/phpgt-dom)
+ [PHP.Gt CSRF](http://stackoverflow.com/questions/tagged/phpgt-csrf)
+ [PHP.Gt Database](http://stackoverflow.com/questions/tagged/phpgt-database)

Join the [PHP.Gt developer's community on Google+](https://plus.google.com/communities/100081733478029883187) to keep up to date with news and share your creations.

Report bugs on the [Github issue tracker](https://github.com/BrightFlair/PHP.Gt/issues).

Dive into the source.
---------------------
We're open to pull requests, but there are some things to know before you submit your features or bugfixes:

* Read through the [[Coding guidelines]] first. Consistency is key.
* All features must be underpinned with Unit and/or Assertion tests. Specifically, [PHPUnit](http://phpunit.de/) and [Behat/Mink](http://docs.behat.org/en/v2.5/cookbook/behat_and_mink.html) are used as the testing frameworks.
* Each code push or pull request is tested on build servers running at [Travis CI](https://travis-ci.org/BrightFlair/PHP.Gt) and [Circle CI](https://circleci.com/gh/BrightFlair/PHP.Gt).
* Code quality is maintained on [Scrutinizer-CI](https://scrutinizer-ci.com/g/BrightFlair/PHP.Gt/). As your pull request is made, take a look at the [pull request inspections](https://scrutinizer-ci.com/g/BrightFlair/PHP.Gt/inspections?type=github_pr&orderField=created&orderType=desc) to see how your code affects the overall score.

[trello]: https://php.gt/trello