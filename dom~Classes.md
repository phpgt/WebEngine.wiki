The Document Object Model (DOM) is an API for HTML documents. It provides a structural representation of the document, enabling you to modify its content and visual presentation by using PHP code. PHP natively supports the DOM API, while PHP.Gt extends the functionality to include modern helper features such as CSS query selection and other DOM2 and DOM3 features.

On top of PHP's native [DomDocument](http://www.php.net/manual/en/class.domdocument.php) class, there are three classes added by PHP.Gt:

* **Dom** - a wrapper to DomDocument, representing the actual live HTML tree with various helper functions. This is the object that is passed into `go` methods as `$dom`.
* **DomEl** - a wrapper to [DOMElement](http://www.php.net/manual/en/class.domelement.php), representing a single element, such as the `<body>` or any of it's children. `DomEl` has many helper methods, but directly maps to the native methods and properties of `DOMElement`.
* **DomElCollection** - used by PHP.Gt to represent **any** number of `DomEl` objects. While this could be misinterpreted as a standard DOMNodeList, there is a major difference in that all `DomEl` objects' methods and properties are accessible _through_ the `DomElCollection`, so a `DomElCollection` of a single `DomEl` can be treated as the `DomEl` itself. More on this below.

These classes are essential to the working of PHP.Gt, and therefore are classed as "component" classes, their files being located in the `PHP.Gt/Framework/Component` directory.

## `Dom`
The first purpose of the `Dom` object is automatic parsing of the PageView files. When the object is constructed, it takes the raw HTML string loaded from the PageView(s) and constructs a native `DomDocument` to represent.

This is the object that is actually passed into all `go()` method calls as the `$dom` object, and can be treated as a native PHP `DOMDocument` with extended methods and properties. The class doesn't _actually_ inherit from the `DOMDocument` class, instead it exposes the properties and methods of the underlying object through [magic methods](http://php.net/manual/en/language.oop5.magic.php) (`_call`, `_get` and `_set`).

On top of [all properties and methods of the native `DOMDocument` class](http://uk3.php.net/manual/en/class.domdocument.php), PHP.Gt's `Dom` class exposes:

* `offsetGet($selector, $contextNode = null, $overrideXpath = false)` - Returns a list of DOM elements (type DomEl) that match the provided CSS selector. This function converts the CSS query selector to an XPath query. If `$overrideXpath` is true, $selector is treated as an XPath query and isn't converted. Because `Dom` implementes `ArrayAccess`, array notation can be used to query using CSS selectors.
* `offsetSet($selector, $value)` - replaces zero or more elements matching the given CSS selector with another element.
* `offsetUnset($selector)` - Removes any matching elements from the DOM.
* `offsetExists($selector)` - Checks to see if a given CSS selector matches any elements in the current DOM. Can be invoked using `isset()` or `empty()`.
* `createElement($el, $attrArray = array(), $value = null)` - creates a new element of type `DomEl`. `$el` can be a string of the node type, a native `DOMElement`, or a `DomEl`. `$attrArray` is an associative array of attributes and values. `$value` is the nodeValue of the new element to set.
* `mapData($data, $elementSelector = "*", $attr = "name")` - Loops over all elements in current DOM. Those who's attribute value matches a key in the $data object will have their value set to the value of the data key.

The `Dom` is passed to all `go()` methods as the `$dom` parameter.

## `DomEl`
A wrapper to PHP's native DOMElement. Helper methods have been added, but all methods and properties of the [native PHP DOMElement](http://uk3.php.net/manual/en/class.domelement.php) are still accessible.

When elements of the DOM are returned by querying the `$dom` object using CSS or XPath, they are always instances of the `DomEl` class, however they are usually contained within `DomElCollection` objects (see below).

Methods exposed on the `DomEl` class:

* `appendChild($childEl)` - Adds a node to the end of the list of children of a specified parent node. If the node already exists it is removed from current parent node, then added to the new parent node.
* `cloneNode($deep = true)` - Returns a duplicate of the node on which this method was called. $deep is set to true if the children of the node should also be cloned, or false to clone only the specified node.
* `prependChild($childEl)` - Adds a node to the start of the list of children of a specified parent node. If the node already exists it is removed from the current parent node, then added to the new parent node.
* `appendChildBefore($childEl)` - Adds a node directly before the node on which this method was called.
* `appendChildAfter($childEl)` - Adds a node directly after the node on which this method was called.
* `appendArray($data, $element, $attrArray = array(), $textKey = null)` - Creates multiple child elements within the parent on which the method is called. The number of elements created matches the number of elements in the provided `$data` array. The type of element created is specified as a string (tag name) or element reference as `$element`. The attributes on the new elements to be created are listed in an associative array, `$attrArray`, where the array key will be used as the attribute name and the array value will be used to match on the key of `$data`. `$textKey` specified what `$data` key to use as the textContent of the created element.
* `hasAttribute($attr)` - Returns a boolean value indicating whether the specified element has the specified attribute or not.
* `injectAttribute($attr, $substr, $replacement)` - Replaces any matches of `$substr` with `$replacement` in the element's `$attr` attribute value.
* `remove()` - Removes the element from the tree it belongs to.
* `removeAttribute($attr)` - Removes an attribute from the specified element.
* `removeChildren()` - Removes all children from the specified element (empties the tree).
* `setAttribute($attr, $value)` - Sets an attribute on the specified element.
* `replace($replaceWith)` - Replaces the specified element with `$replaceWith`, removing the specified element from the tree.

## `DomElCollection`
This class represents a collection of 1 or more Dom Elements, but behaves differently to standard DOMNodeLists: All of the properties and methods of the contained `DomEl` objects are accessible through the `DomElCollection` instance, as if you were accessing the `DomEl` itself/themselves.

This means that you don't _need_ to know whether you are dealing with a single `DomEl` or a collection of multiple `DomEl` objects.

For example, you may want to get a reference to all elements with the "hidden" class, and remove them from the DOM:

```php
$dom[".hidden"]->remove();
```

As shown above, it is possible to call a method on the returned `DomElCollection` itself, and the outcome is the method is called on all the `DomEl` objects contained within the collection.

Another example:

```php
$dom["span#loginMessage"]->textContent = "Hello, World!";
```

The above snippet shows the textContent being set on a span element. We can safely assume that this is being done on a single element, because we are dealing with an ID, but it is possible to set the property of all matching elements in this way.

For more precise coding, removing any ambiguities of how many elements are being affected, the DomElCollection can be treated as a standard DomNodeList by accessing it as an array:

```php
// Only set the textContent of the *first* matching element.
$dom["span#loginMessage"][0]->textContent = "Hello, World!";
```

Methods exposed on the `DomElCollection` class:

* `/* All methods of DomEl */`
* `removeElement($element)` - Removes a DomEl from the collection by index or by reference.
* `appendToAttribute($attr, str)` - appends a given string to the attribute of all elements within the collection.
* `map($callback, $callbackArg)` - Applies the given callback to the internal array, passing an array of arguments to send into scope of callback.
* `getElArray()` - Returns the internal array of elements.
* `cloneNodes()` - Returns a new DomElCollection containing clones of all elements.
* `checkElementsInDom()` - Makes sure all elements are still present in DOM, fixes any problems.
* `shuffle()` - Randomises the order of the element's children.

***

This page shows how to manipulate the DOM using standard techniques, the next page shows how to use CSS selectors to query the DOM and obtain references to elements.

[Next page - CSS selectors](dom~css-selectors)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)