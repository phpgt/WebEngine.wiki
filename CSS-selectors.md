In CSS, pattern matching rules determine which style rules apply to elements in the document. These patterns, called selectors, may range from simple element names to rich contextual patterns. If all conditions in the pattern are true for a certain element, the selector matches the element.

To obtain a list of elements that match a CSS selector, you can call the `css($selector)` method on the `$dom` object, or access the `$dom` object as an associative array: `$dom[".your.css#selector"]`. Throughout the examples, the associative-array (shorthand) method will be used.

## Tag selectors
The simplest way to select an element or elements is by selecting the tag of the element(s). For example, to select all `<li>` elements in the whole document, use the following selector: `$dom["li"]`.

## Class selectors
Classes can be added to elements within their "class" attribute as a collection of class names separated by spaces. These class names are indexed in memory by the DOM processor for quick access. They are represented in CSS by the class name prefixed with a period (.). Multiple classes can be selected upon within the same selector.

To select an `<li>` element with a class of "active", use the following selector: `$dom["li.selected"]`, and to select any element with a class of "small" _and_ "blue": $dom[".small.blue"].

## ID selectors
// TODO.

## Attribute selectors
// TODO.

## Hierarchical selectors
// TODO.

