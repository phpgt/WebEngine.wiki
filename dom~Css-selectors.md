In CSS, pattern matching rules determine which style rules apply to elements in the document. These patterns, called selectors, may range from simple element names to rich contextual patterns. If all conditions in the pattern are true for a certain element, the selector matches the element.

To obtain a list of elements that match a CSS selector, you can call the `css($selector)` method on the `$dom` object, or access the `$dom` object as an associative array: `$dom[".your.css#selector"]`. Throughout the examples, the associative-array (shorthand) method will be used.

## Tag selectors
The simplest way to select an element or elements is by selecting the tag of the element(s). For example, to select all `<li>` elements in the whole document, use the following selector: `$dom["li"]`.

## Hierarchical selectors
The DOM represents a hierarchical tree of elements. All elements are typically within a root element, such as `<body>`. It is useful to select elements that exist as children of others, which is done by linking selectors together separated by spaces.

To select all `<li>` elements that are within a `<ul>` parent: `$dom["ul li"]`.

To select all `<li>` elements that are within a `<ol>` parent: `$dom["ol li"]`.

## ID selectors
It is possible to select elements on any attribute they contain within HTML, but the `id` attribute is a uniquely indexed attribute, meaning that selecting on an ID is extremely quick and efficient for the CSS processor. In CSS, to select an element with a particular ID, the hash character is used followed by the ID value.

Example HTML:
```html
... some more html ...

<ul id="productList">
    <li class="new red">Product 1</li>
    <li class="red">Product 2</li>
    <li class="new blue">Product 3</li>
</ul>

... some more html ...
```

To select the UL in the example above, it can be selected using its ID like this: `$dom["ul#productList"]`, or simply `$dom["#productList"]` because the tag name isn't any more specific than the ID itself.

Note that there is more HTML surrounding this element. This HTML could be extremely complicated and lengthy. To select the LI elements within the list, rather than using a hierarchical selector of `ul li` as in the previous example, specifying the ID of the UL to search within will direct the CSS processor directly to that UL (because it is indexed) and the surrounding complex HTML will be ignored, not adding any processing time to your application. To select the three LI elements: `$dom["ul#productList li"] // starting to combine selector techniques` .

Removing the ID selector from the previous selector would still select the three LIs, but as we don't know what the surrounding HTML contains, it may select other LIs across the document. Therefore, combining techniques like this not only speeds up the application, but removes ambiguity for developers and designers.

## Class selectors
Multiple classes can be added to elements within their "class" HTML attribute as a collection of class names separated by spaces. Note that the term 'class' doesn't have any significance to object-oriented "classes" at all. Class names are indexed in memory by the DOM processor for efficient selection, but there is one significant difference between a class selector and an ID selector: IDs are unique across the whole document, but classes can occur more than once, shared amongst various elements. 

Classes are represented in CSS by the class name prefixed with a period (.). Multiple classes can be selected upon within the same selector.

Using the HTML example in the section above, to select only the products with the `new` class: `$dom["ul#productList li.new"]`. This will select two LIs. To be even more specific and only select `new` and `red` products: `$dom["ul#productList li.new.red"]`. This will select only one matching LI. 

## Attribute selectors
Tag names, IDs and classes are all indexed by the browser to allow for efficient selection, however sometimes it is required to select upon other attributes.

For instance, `<input>` elements have a `type` attribute used to differentiate the type of input it consumes, such as "number", "email", "date", etc. It may be of use to style these types differently, and this can be done by selecting on the "type" attribute as follows:

```php
$dom["input[type='date']"]                     // Selects all "date" types.
$dom["ul#productList li input[type='submit']"] // Selects submit inputs within product list items.
```

## Putting it all together
This page only touches the surface of the capabilities of CSS. There are lots of extra techniques to help your application development.

For instance, there are different types of hierarchical selectors, such as the 'direct child' selector which is a greater than symbol (`>`). This only matches elements that are direct children of the parent, ignoring any deeper elements in the hierarchy.

`$dom["body > header h1#title a.btn.active, body > header form > button"]`

This selector matches the combination of two selectors, noted with the comma separator. For more understanding and further reading of CSS selectors, [read the MDN article "Getting started with selectors"](https://developer.mozilla.org/en-US/docs/CSS/Getting_Started/Selectors).

***

This page shows how to select certain elements from the DOM. What is returned by the `$dom` object in PHP is always a `DomElCollection`. On the next page you will learn how to use the DomElCollection to manipulate the DOM and build dynamic web pages.

[Next page - DomElCollection](dom~DomElCollection)

[Back to documentation](Documentation)