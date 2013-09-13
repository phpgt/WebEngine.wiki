Each page within an application has its own PageCode and `go` method, where PHP can be executed in context of the current page.

It is quite common to need to execute the same code over several pages, or even over several applications. There is generally two ways to do this:

1. Use a _Common PageCode class to execute code over multiple pages within your application.
2. Use a PageTool to share code snippets across multiple pages or multiple applications.

If you find you are needing to repeat code within multiple PageCode classes, the simplest answer would be to use a _Common PageCode to contain the repeat code. For example, a simple snippet of code can be used to mark which navigation element is 'selected' according to the current URL:

```php
<?php class MyPage_PageCode extends PageCode {

public function go($api, $dom, $template, $tool) {
    // Add the class of "selected" to anchors within the menu with a matching href to the current URI.
    $linkList = $dom["ul#linkList li"];
    foreach($linkList as $link) {
        $href = $link["a"]->getAttribute("href");
        if($href == $_SERVER["REQUEST_URI"]) {
            $link->classList->add("selected");
        }
    }

    // Continue with the page's code...
    $result = $api["Test"]->doSomething();
    foreach($result as $testRow) {
        $this->compute($testRow);
    }
}

private function compute($row) {
    // ...
}

}#
```

To allow the code snippet to be executed across all pages within our application, we can extract it and place it inside `_Common.php`, like so:

```php
<?php _Common_PageCode extends PageCode {

public function go($api, $dom, $template, $tool) {
    // Add the class of "selected" to anchors within the menu with a matching href to the current URI.
    $linkList = $dom["ul#linkList li"];
    foreach($linkList as $link) {
        $href = $link["a"]->getAttribute("href");
        if($href == $_SERVER["REQUEST_URI"]) {
            $link->classList->add("selected");
        }
    }
}

}#
```

## Sub-directories and class names
Like _Header and _Footer PageView files, _Common PageCode classes are invoked on **every page that is in the same directory or deeper**. However, unlike _Common PageView files, **multiple _Common PageCode classes can be nested** to allow pages within deeper directories to have multiple _Common PageCode classes invoked on them in order of directory hierarchy.

Throughout you application's PageCode directories, there can be multiple `_Common.php` files, but due to all class names having to be unique within object oriented programming, each class's name is made up of the its containing directory (with slashes replaced with underscores), followed by "_Common_PageCode".

For example:
```
ApplicationRoot
 - PageCode
 - - Subdirectory
 - - _Common.php       # Contains "Subdirectory_Common_PageCode" class.
 - - Example.php       # Both _Common PageCode classes are called before Example.
 - _Common.php         # Contains "_Common_PageCode" class.
 - Index.php           # Only the sibling _Common PageCode is called before Index.

```

## Order of execution
PageCode classes are executed by calling the `go` method, in a set order:

* First, the deepest _Common PageCode's `go` method is called ...
* followed by all other _Common PageCode class's `go` methods, working up the directory hierarchy.
* Finally, the current page's PageCode has its `go` method called.

If a _Common PageCode is required to be run after the current page's PageCode's `go` method, the `endGo` function can be added to the _Common PageCode class, which will be called _after_ any other PageCode's `go` methods.

## Further abstraction into PageTools
Using _Common code across your application is limited by two factors:

* The functionality is dependant upon the directory hierarchy.
* The functionality is only shared within a single application.

When snippets of code seem to fit into reusable chunks, they can be extracted into PageTool classes. PageTools don't automatically have their `go` method invoked, and can have their public methods called at any point where the `$tool` object is in scope.

***

[Next page - Client-side assets and the Manifest](structure~Manifest)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)