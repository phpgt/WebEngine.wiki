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
    $liList = $dom["ul#colourList li"];

    foreach($liList as $li) {
        $span = $li["span.colour"];
        $span->classList->add(
            array_rand($colourArray, 1)
        );
    }
}
}#
```