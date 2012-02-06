The first thing to know about PHP.Gt is that it isn't trying to create anything revolutionary. Its three main purposes are:

1. To utilise web technologies in their desired purpose, to their fullest potential.
2. To provide abstraction in every layer, making development incredibly simple and efficient.
3. To take away the need for time consuming and boring / repetitive parts of development.

Utilising web technologies
--------------------------
The core technologies that run websites and web applications have been around for decades. HTML, SQL, PHP, JavaScript and CSS make up most of what is pumped out by your web server. They are all very fitting and capable at what they do, yet it is very uncommon to see them used to their full potential. Usually, HTML and SQL always creep their way into PHP, along with styling being put in JavaScript and JavaScript making its way into HTML.

PHP.Gt decouples the core web technologies from each other, generating a much cleaner and more extensible codebase for each project it powers. Within every PHP.Gt application, you will find:

* HTML - all HTML that is output, from anywhere in the application, is stored in HTML files, and will never be found in PHP or anywhere else.
* SQL - every possible database action is split into its own self-contained SQL statement, which is stored in its own appropriately-named SQL file.
* JavaScript - enhancing client-side code is split over multiple files for code maintainability, and compiled into one script, speeding up the application and hiding your code from prying eyes.
* CSS - much like JavaScript usage within PHP.Gt, style sheets are split over multiple files and compiled into one when necessary.
* PHP - Each page request's logic is performed in its own PHP file, where the appropriate dependencies are injected just at the right point, ensuring access to the SQL and HTML needed to make the page come to life.

Abstraction Layers
------------------
There are three main abstraction layers that are exposed by PHP.Gt:

* API (Application Programming Interface) - an abstraction layer that provides data access and manipulation, that can be accessed from within your Page Code and automatically provided as a JSON or XML webservice where necessary.
* DOM (Document Object Model) - a unified method of manipulating the elements of the page's HTML, and accessing templated elements from PHP or JavaScript, where necessary.
* Page Tools - shared, reusable web elements that can be easily dropped into any page to provide extensible functionality, typically common paradigms such as blogs, picture galleries and forums.

With these three layers of abstraction, PHP.Gt's principals can be applied to almost any model of web application. For some examples of how easily typical web applications can be created using PHP.Gt, [check out the example applications on the PHP.Gt website.](http://PhpGt.com/Examples.html) 

Development efficiency
----------------------
blah

History
=======

Gt Framework
------------
blah

Versions
--------
blah

Templating Engine
-----------------
blah