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

}?>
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

}?>
```