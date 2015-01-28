Classes and namespaces
======================
Throughout all projects, [Composer](http://getcomposer.org) is used to autoload classes. The autoloader is set up automatically for you, so you can reference classes within your project without having to use `require`, `include`, etc.

All classes you create within your project should be stored within the `src/Class` directory, organised however you wish, in compliance with the [PSR-4](http://www.php-fig.org/psr/psr-4/) standard. A quick summary of the PSR-4 standard is as follows:

> All class names should map to their containing directories. Directories should be used to organise classes into namespaces. For example, in an online shop, the "Product" class would be located in the directory `src/Class/Shop/Product.php`, and in the "My Online Store" project its fully-qualified class name would be `\MyOnlineStore\Shop\Product`.

Naming conventions
------------------
Every class's name is a [singular noun](https://en.wikipedia.org/wiki/Grammatical_number#Singular_versus_plural) that literally describes what it is or what it does. The namespaces follow the same rule.

Namespaces are used to avoid class name collisions, which can be avoided in most cases by setting the first ?namespace block? to your application's identifier (e.g. MyApp, or CompanyName). ?sub-namespaces? describe the hierarchical relation between the classes within the application and use [PSR-4] naming convention to map directly to their paths on disk. There is no requirement for class names to refer to the namespace they are contained within, therefore a deep namespacing structure should be avoided unless necessary.

### Examples
* The `StructuredData` namespace holds classes that represent a hierarchical set of data. Each structured data element is represented by a `Container` class, in which is stored one or more `Component` classes. These classes are used to serialise to JSON, XML, YAML or other structured data formats.
* The `Request` namespace contains classes directly relating to applications' HTTP requests. Within the namespace, a `HeaderList` class is used to parse the HTTP header fields (note that the class is not called `HeaderFields`, as that would break the singular noun rule).