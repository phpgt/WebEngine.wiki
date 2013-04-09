The Document Object Model (DOM) is an API for HTML documents. It provides a structural representation of the document, enabling you to modify its content and visual presentation by using PHP code. PHP natively supports the DOM API, while PHP.Gt extends the functionality to include modern helper features such as CSS query selection and other DOM2 and DOM3 features.

On top of PHP's native [DomDocument](http://www.php.net/manual/en/class.domdocument.php) class, there are three classes added by PHP.Gt:

* **Dom** - a wrapper to DomDocument, representing the actual live HTML tree with various helper functions. This is the object that is passed into `go` methods as `$dom`.
* **DomEl** - a wrapper to [DOMElement](http://www.php.net/manual/en/class.domelement.php), representing a single element, such as the `<body>` or any of it's children. `DomEl` has many helper methods, but directly maps to the native methods and properties of `DOMElement`.
* **DomElCollection** - used by PHP.Gt to represent **any** number of `DomEl` objects. While this could be misinterpreted as a standard DOMNodeList, there is a major difference in that all `DomEl` objects' methods and properties are accessible _through_ the `DomElCollection`, so a `DomElCollection` of a single `DomEl` can be treated as the `DomEl` itself. More on this below.

These classes are essential to the working of PHP.Gt, and therefore are classed as "component" classes, their files being located in the `PHP.Gt/Framework/Component` directory.

## `Dom`
The first purpose of the `Dom` object is automatic parsing of the PageView files. When the object is constructed, it takes the raw HTML string loaded from the PageView(s) and constructs a native `DomDocument` to represent.

This is the object that is actually passed into all `go()` method calls as the `$dom` object, and can be treated as a native PHP `DOMDocument` with extended methods and properties. The class doesn't _actually_ inherit from the `DOMDocument` class, instead it exposes the properties and methods of the underlying object through [magic methods](http://php.net/manual/en/language.oop5.magic.php) (`_call`, `_get` and `_set`).

On top of all properties and methods of the native `DOMDocument` class, PHP.Gt's `Dom` class exposes:

* `offsetGet($selector, $contextNode = null, $overrideXpath = false)` - Returns a list of DOM elements (type DomEl) that match the provided CSS selector. This function converts the CSS query selector to an XPath query. If `$overrideXpath` is true, $selector is treated as an XPath query and isn't converted. Because `Dom` implementes `ArrayAccess`, array notation can be used to query using CSS selectors.
* `offsetSet($selector, $value)` - replaces zero or more elements matching the given CSS selector with another element.
* `offsetUnset($selector)` - Removes any matching elements from the DOM.
* `offsetExists($selector)` - Checks to see if a given CSS selector matches any elements in the current DOM. Can be invoked using `isset()` or `empty()`.
* `createElement($el, $attrArray = array(), $value = null)` - creates a new element of type `DomEl`. `$el` can be a string of the node type, a native `DOMElement`, or a `DomEl`. `$attrArray` is an associative array of attributes and values. `$value` is the nodeValue of the new element to set.
* `mapData($data, $elementSelector = "*", $attr = "name")` - Loops over all elements in current DOM. Those who's attribute value matches a key in the $data object will have their value set to the value of the data key.

The `Dom` is passed to all `go()` methods as the `$dom` parameter.

## `DomEl`
A wrapper to PHP's native DOMElement. Helper methods have been added, but all methods and properties of the native DOMElement are still accessible.

When elements of the DOM are returned by querying the `$dom` object using CSS or XPath, they are always instances of the `DomEl` class, however they are usually contained within `DomElCollection` objects (see below).

Methods exposed on the `DomEl` class:

* `appendChild($childEl)` - 
* `cloneNode($deep = true)` - 
* `prependChild($childEl)` - 
* `appendChildBefore($childEl)` -
* `appendChildAfter($childEl)` - 
* `appendArray($data, $element, $attrArray = array(), $textKey = null)` - 
* `hasAttribute($attr)` - 
* `injectAttribute($attr, $substr, $replacement)` - 
* `insertBefore(
* `remove()` - 
* `removeAttribute($attr)` -
* `removeChildren()` - 
* `setAttribute($attr, $value)` - 
* `replace($replaceWith)` - 

## `DomElCollection`
