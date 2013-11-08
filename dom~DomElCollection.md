The `$dom` object is used as the entry point to DOM Manipulation for the current page. It is important to note that it will **always** return a `DomElCollection` object containing the requested elements, even if only one element is required. A `DomElCollection` can be seen as a typical `NodeList` but with one major advantage: all properties and methods of the contained `DomEl` objects are accessible through the `DomElCollection` instance, as if you were accessing the `DomEl` itself/themselves.

This means that you don't _need_ to know whether you are dealing with a single `DomEl` or a collection of multiple `DomEl` objects.

For example, given the following HTML:

```html
<!doctype html>
<div id="container">
    <p>I am the first paragraph!</p>
    <p>I am the second paragraph!</p>
    <p>I am the third paragraph!</p>
</div>
```

Rather than having to loop over all paragraph elements to change their content, the following use of the `$dom` object will change all three paragraphs to display "changed" :

```php
$dom["div#container p"]->textContent = "changed";
```

The above functionality is inspired by popular client-side libraries such as [jQuery](http://api.jquery.com/jQuery/), treating a collection as a single mutable object.

## Obtaining a DomElCollection
There are two main ways you can obtain a reference to a DomElCollection: By querying the `$dom` object itself (selecting elements via CSS or XPath queries) or by querying individual `DomEl` objects to obtain children elements.

For example, the following code will select a number of LI elements, and then loop over each LI and add a random colour name to a span within the element.

```
<?php class Test_PageCode extends PageCode {

public function go($api, $dom, $template, $tool) {
    $colourArray = array("Red", "Green", "Blue", "Orange", "Magenta", "White", "Black");

    // Select a DomElCollection, containing a number of LI elements.
    $liList = $dom["ul#colourList li"];

    // Loop over the DomElCollection, acting upon each LI element.
    foreach($liList as $li) {
        // Select a SPAN element with a className of "colour".
        $span = $li["span.colour"];
  
        // Add a random colour (from the above array) to the className.
        $span->classList->add(
            array_rand($colourArray, 1)
        );
    }
}

/*
// Produces a structure similar to this:
<ul id="myList">
    <li>
        <span class="colour red">First element</span>
    </li>
    <li>
        <span class="colour white">Second element</span>
    </li>
    <li>
        <span class="colour blue">Third element</span>
    </li>
</ul>
*/
}#
```

The point in the code sample above is to show how elements can be selected from other elements, keeping the context of the parent.

> Mix up the order of elements in a page by using the `shuffle()` method on any `DomElCollection`.

## Working with individual elements
Not all situations work when methods on collections are applied to all contained elements - it is common to only want to manipulate a single element.

Firstly, if you _know_ there is only one element within a collection, such as when querying for an element by ID, you can safely work with the returned DomElCollection knowing that there it only ever represents a single element.

To work with single elements from within a collection, Much like you can create sub-queries by accessing the collection as an associative array (`$element[".sub-query"]`), DomElCollections can be accessed as an indexed array (`$element[0]`), exactly in the same way as a [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) can be traversed in JavaScript.

***

This page shows how elements are handled within helper containers. On the next page you will learn how to create and remove elements directly, and use some helper functions to perform automatic element creation.

[Next page - Creating and removing elements](dom~create-remove-elements)

[Back to documentation](Documentation)