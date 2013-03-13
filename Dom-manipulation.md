## Manipulating the DOM
PHP.Gt comes with a powerful DOM manipulation engine to allow you to modify the html (from a `PageView` for example) before returning it to the client.  The DOM is made available to all `PageCode` and `PageTool` objects as the second parameter to their go(...) function.

The $dom object can selected-from using either css or xpath queries.  These queries will always return a `DomElementCollection` object, and method calls to the `DomElementCollection` will be applied to ALL `DomEl`s in the collection.

You can also select from a `DomElementCollection` (and the selection will be applied to all `DomEl`s in it), using the same syntax.

### Accessing the DOM via CSS selectors
  * Syntax:  `$dom->css("css selector string");`
  * Shorthand: `$dom["css selector string"]; // Note the use of square brackets.`

Most of the CSS standard selection mechanisms are supported, with the notable exception of `:nth-child` and similar pseudo-selectors.

### Accessing the DOM via XPath
  * Syntax: `$dom->xpath("xpathSel/ectorString");`

All valid XPath expressions are supported (they are passed-through to the [PHP DomXPath](http://www.php.net/manual/en/domxpath.query.php) method).

Querying using xpath has a benefit over CSS selection when applied to a `DomElementCollection` or `DomEl` fragment, in that you can access parents (or even the whole DOM), rather than being restricted to accessing within the current fragment.  For example, 
```php
$domFragment->xpath("..");
```
would return the `$domFragment`s parent element rather than only looking inside the `$domFragment`.  The query is run in the context of the $domFragment though, so:
```php
$domFragment->xpath("//a");
```
will return all `a` children of the fragment, rather than all `a`s in the whole dom.

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)