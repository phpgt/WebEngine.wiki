Auth provides a simple wrapper to the HybridAuth OpenAuth library, which extends the functionality of OpenAuth by adding profile interaction via a simple API.

To use, pass an array of provider names with id/secrete pairs into the `Auth` constructur and call the `login`/`logout` functions when needed.

When using one (or arbitary) login providers, user profile properties can be accessed directly from the `Auth` object.

Example:
```php
<?php class Test_PageCode extends PageCode {

public function go($api, $dom, $template, $tool) {
    $providers = array(
        "Google" => ["id" => "1234", "secret" => "5678"],
        "Twitter" => ["id" => "2345", "secret" => "6789"],
    );

    $auth = new Auth($providers);
    if(isset($_GET["Login"])) {
        // Assume the provider is set in the Login querystring parameter.
        $auth->login($_GET["Login"]);
    }

    // Check if authenticated:
    if($auth->isAuthenticated) {
        // Do something with their data, like this:
        $message = "Hello, " . $auth->firstName;
    }
}

}#
```

## Creating a full login experience using the `User` class
// Todo.