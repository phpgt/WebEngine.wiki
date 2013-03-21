PHP.Gt comes with a powerful DOM manipulation engine to allow you to modify the HTML from your PageViews before returning it to the browser. The DOM is made available to all `PageCode` and `PageTool` objects as the second parameter to their `go(...)` function.

The `$dom` object can queried using either CSS or XPath selectors. These queries will always return a `DomElCollection` object representing the list of matching `DomEl` objects. Properties and methods on the `DomEl` object (such as `appendChild()`, `insertBefore()`, `textContent` and `classList`) are mapped through to the containing `DomElCollection`. You can also query from a `DomElCollection` (and the selection will be applied to all `DomEl`s in it), using the same syntax.

### Accessing the DOM via CSS selectors
  * Syntax:  `$dom->css("css selector string");`
  * Shorthand: `$dom["css selector string"]; // Note the use of square brackets.`

The current state of the CSS selection mechanism is up to (CSS level 2.1)[http://www.w3.org/TR/CSS21/]

### Accessing the DOM via XPath
  * Syntax: `$dom->xpath("xpathSelectorString");`

All valid XPath expressions are supported (they are passed-through to the [PHP DomXPath](http://www.php.net/manual/en/domxpath.query.php) method).

Querying using xpath has a benefit over CSS selection when applied to a `DomElCollection` or `DomEl` fragment, in that you can access parent nodes (or even the DOM root), rather than being restricted to accessing children of the current node.  For example, 
```php
$domFragment->xpath("..");
```
would return the `$domFragment`s parent element rather than only looking inside the `$domFragment`.  The query is run in the context of the $domFragment though, so:
```php
$domFragment->xpath("//a");
```
will return all `a` children of the fragment, rather than all `a`s in the whole DOM.

## Manipulating the DOM
As the DOM manipulation in PHP.Gt simply extends the existing functionality of PHP's built-in DOM, DOM manipulation is achieved using familiar techniques.



[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)