> **template** (n) - A document or file having a preset format, used as a starting point for a particular application so that the format does not have to be recreated each time it is used.

One of the core concepts within PHP.Gt is a strict separation of concerns throughout the code to avoid [tight coupling](http://stackoverflow.com/questions/2832017/what-is-the-difference-between-loose-coupling-and-tight-coupling).

When building up a dynamic page, such as outputting list items for records in a database table, it is tempting to emit HTML from your PHP code but **this should be avoided at all costs**. Outputting strings of HTML from PHP - or even creating DOM elements and inserting them into the page - is bad practice for two reasons:

1. If the HTML markup needs changing, it has to be done from within the PHP code where it is outputted, adding a level of ambiguity to the code.
2. When complex structures need outputting, the code becomes difficult to read and developers are prone to mistakes. Forgetting to close an HTML tag in PHP can lead to broken design, and finding the error becomes highly confusing, as the problem won't be within the HTML.

To avoid these pitfalls, the use of template elements is recommended.
***

## Using the `<template>` element

> **NOTE: The `<template>` element feature is part of the upcoming HTML5 specification, and is still in development. Until the specification is standardised, use the `data-template` feature below.**

The HTML `<template>` element, [as defined here by W3C](https://dvcs.w3.org/hg/webcomponents/raw-file/tip/spec/templates/index.html), represents a template in your markup. It contains "template contents"; essentially **inert chunks of cloneable DOM**. Think of templates as pieces of scaffolding that you can use (and reuse) throughout the lifetime of your app.

To create a templated content, declare some markup and wrap it in the `<template>` element:

```html
<template id="mytemplate">
  <img src="" alt="great image">
  <div class="comment"></div>
</template>
```

Within `go()` methods in PHP.Gt, all templated elements are accessible via the `$template` associative array. To obtain a clone of the templated element above, you should use the `id` of the template as the array key: `$element = $template["mytemplate"];`

`$element` is now a **cloned** reference to an HTML element containing the nodes specified in the markup. Its children can be queried with CSS selectors or DOM methods, and the children can be used to build up the page. The cloned `<template>` element behaves like an ordinary element, apart from the node itself is removed from the DOM when the page renders, leaving behind only its children elements in place.

## Using the `data-template` attribute

Another method of extracting elements out of the original DOM for cloning is by adding the `data-template` attribute to the existing element. Any element with an attribute of `data-template` is removed from the DOM and placed into the `$template` array, its key being whatever the value of the attribute is.

For example, in the following HTML, no `<option>` elements will render by default:

```html
<h1>Please make a choice</h1>
<select id="myChoice">
    <option data-template="ChoiceOption">
        Choice X
    </option>
</select>
```

The `<select>` element can be populated with a few choices using the following method:

```php
<?php class Example_PageCode extends PageCode {

public function go($api, $dom, $template, $tool) {
    $list = array(
        1 => "One",
        2 => "Two",
        3 => "Three",
    );
    $select = $dom["#myChoice"];
    foreach($list as $key => $value) {
        $option = $template["ChoiceOption"];
        $option->setAttribute("value", $key);
        $option->textContent = $value;
        $select->appendChild($option);
    }
}

}?>
```

## Accessing template elements from JavaScript

***

Now that you know how to use templates, you can learn how to connect your website or application to a data source through the `$api` object. A combination of `$api` and `$template` usage makes fast application prototyping possible within PHP.Gt.

[Next page - API access](api-access)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)