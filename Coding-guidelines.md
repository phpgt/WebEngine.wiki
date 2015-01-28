Following coding guidelines is highly recommended in order to enhance overall software structural quality and help improve maintainability.

This page defines general principals on programming style, practices and methods for each aspect within your application, and should be taken as advice and recommendations on project decisions rather than a set of strict rules. Feel free to define your own coding guidelines to adhere to.

Files and directories
=====================
A quick definition of different capitalisation techniques:

* `lowercase` - all characters are lowercase throughout the word(s).
* `UPPERCASE` - all characters are uppercase throughout the word(s).
* `camelCase` - lowercase first character, then uppercase first character of each compound word.
* `PascalCase` - like camel case, except the first character is capitalised.
* `uri-case` - all lowercase with hyphenated words.

All files within projects are intended to be case-insensitive, allowing developers to make their own capitalisation decisions. A recommended approach is as follows:

* All directories used as containers for main sections of project layout should be `PascalCase` e.g. such as the `Class`, `Page`, `Script`.
* All classes and namespaces should be `PascalCase` e.g. `\MyApp\Page\Team\Bruce`, `\Gt\StructuredData\Container`.
* All class files should be `PascalCase` e.g. `Spreadheet.php`, `DataReader.php`.
* Any file or directory accessible via a URI should be `uri-case` e.g. `contact-us.html`, `robots.txt`, `photo-of-my-cat.jpg`.

Classes and namespaces
======================
Throughout all projects, [Composer](http://getcomposer.org) is used to autoload classes. The autoloader is set up automatically for you, so you can reference classes within your project without having to use `require`, `include`, etc.

All classes you create within your project should be stored within the `src/Class` directory, organised however you wish, in compliance with the [PSR-4](http://www.php-fig.org/psr/psr-4/) standard.

 The `src/Class` directory is already set up as an autoloader source. As an example, the `MyStore` online shop's `Product` class can be defined in `src/Class/Shop/Product.php`, and accessed from anywhere using the fully-qualified class name `\MyStore\Shop\Product`.

Class naming conventions
------------------------
Every class's name is a [singular noun](https://en.wikipedia.org/wiki/Grammatical_number#Singular_versus_plural) that literally describes what it is or what it does. The namespaces follow the same rule.

Namespaces are used to avoid class name collisions, which can be avoided in most cases by setting the base namespace block to your application's identifier (e.g. MyApp, or CompanyName). Sub-namespaces describe the hierarchical relation between the classes within the application and use [PSR-4](http://www.php-fig.org/psr/psr-4/) naming convention to map directly to their paths on disk. There is no requirement for class names to refer to the namespace they are contained within, therefore a deep namespacing structure should be avoided unless necessary.

### Examples

#### Project classes
* In a project called "My Online Store", the collection of classes relating to e-commerce are contained within the `\MyOnlineStore\Shop` namespace, and include `Product`, `Category`, `Offer`, etc.

#### Internal classes
* The `StructuredData` namespace holds classes that represent a hierarchical set of data. Each structured data element is represented by a `Container` class, in which is stored one or more `Component` classes. These classes are used to serialise to JSON, XML, YAML or other structured data formats. The fully-qualified class names are `\Gt\StructuredData\Container`, `\Gt\StructuredData\Component`.
* The `Request` namespace contains classes directly relating to applications' HTTP requests. Within the namespace, a `HeaderList` class is used to parse the HTTP header fields (note that the class is not called `HeaderFields`, as that would break the singular noun rule). The fully-qualified class name is `\Gt\Request\HeaderList`.

Indentation and whitespace
==========================

* Tabs should be used for indentation. 
    * The tab character is specifically designed for indenting.
    * Tabs allow developers to adjust the indentation size without affecting source code.
    * It's impossible to half-indent something with tabs.
* All trailing whitespace should be banished.
    * A [git hook](https://www.kernel.org/pub/software/scm/git/docs/v1.6.1.3/githooks.html) could be used to achieve this.
    * [Sublime Text](http://sublimetext.com) users can use the [Trailing Spaces](https://packagecontrol.io/packages/TrailingSpaces) package.