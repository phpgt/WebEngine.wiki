Within certain applications, a PageView for each requestable page becomes impossible. For example, when building a dynamic application such as a blog or photo gallery, where each article and photo will require a unique URL, it would be a very bad idea to create a separate PageView for each article or photo.

Instead, a dynamic PageView can be used to provide a base markup that will be applied to all PageViews requested in or under the currently selected directory.

For example, a photo gallery could exist at `/Gallery.html`, and each photograph could have its own requestable PageView to provide links and more information on the image (e.g. `/Gallery/Funny+Cat.html`, `/Gallery/Snow.html`, `/Gallery/Pretty+Girl.html`).

To achieve this, a `_Dynamic.html` PageView file can be placed within the `/Gallery` directory, and this will cause all pages and sub-pages within the `/Gallery` directory to exist; their content being the same (provided by the dynamic file), allowing a [_Common PageCode][missing-link] to inject content into each requested page. This means that *any* request will return `200 OK` (even if it is obviously not a real page, such as `/Gallery/A/Totally/Made/Up/Url.html`), so it will be the job of the _Common PageCode to check the requested URL and throw 404 errors where necessary.

## Bringing it all together
The combination of having a _Dynamic PageView containing [templated elements](missing-link) and a _Common PageCode means that only one template needs to be made for each part of your application, and each entity within the application (whether that's an article/photo/etc.) has its own unique URL - perfect for bookmarking, and improving search engine rankings.

An example use of this would be a dictionary application, where the word to be defined would be placed as the page name, and its definition can be shown back to the user if there is a definition stored in the database for the requested word.

`/Dictionary/_Dynamic.html`
```html
<!doctype html>
<h1>Word goes here</h1>
<p>The definition of this word is: <span id="definition">definition goes here</span>
```

`/Dictionary/_Common.php`
```php
<?php class Dictionary_Common_PageCode extends PageCode {

public function go($api, $dom, $template, $tool) {
    $word = FILE; // FILE is the name of the requested file, without an extension.
    $dbResult = $api["Dictionary"]->findDefinition(["word" => $word]);

    if(!$dbResult->hasResult) {
        // There is no record matching that word in the database.
        throw new HttpError(404);
    }

    $dom["h1"]->textContent = $dbResult["word"];
    $dom["span#definition"]->textContent = $dbResult["definition"];
}

}?>
```

***

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)