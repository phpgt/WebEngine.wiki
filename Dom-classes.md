The Document Object Model (DOM) is an API for HTML documents. It provides a structural representation of the document, enabling you to modify its content and visual presentation by using PHP code. PHP natively supports the DOM API, while PHP.Gt extends the functionality to include modern helper features such as CSS query selection and other DOM2 and DOM3 features.

On top of PHP's native [DomDocument](http://www.php.net/manual/en/class.domdocument.php) class, there are three classes added by PHP.Gt:

* **Dom** - a wrapper to DomDocument, representing the actual live HTML tree with various helper functions. This is the object that is passed into `go` methods as `$dom`.
* **DomEl** - a wrapper to [DOMElement](http://www.php.net/manual/en/class.domelement.php), representing a single element, such as the `<body>` or any of it's children. `DomEl` has many helper methods, but directly maps to the native methods and properties of `DOMElement`.
* **DomElCollection** - used by PHP.Gt to represent any number of `DomEl` objects. While this could be seen as a standard DOMNodeList, there is a major difference in that all `DomEl` objects' methods and properties are accessible _through_ the `DomElCollection`, so a `DomElCollection` of a single `DomEl` can be treated as the `DomEl` itself. More on this below.

// TODO: Complete.