There are two files you need to be aware of when creating pages within your project: the HTML source file, known as the Page View, and the PHP code that is used to manipulate the page and provide logic, known as the Page Logic.

Within the `src/Page` directory, Views and Logics are tightly connected by their filename. A view file `my-page.html` is backed up with logic in `my-page.php`.

Here's an example that displays the current time to the page, using the standard DOM object:

### clock.html
```html
<!doctype html>
<h1>
    <span>The time is</span>
    <span id="hour">00</span>
    :
    <span id="minute">00</span>
</h1>
```

### clock.php
```php
<?php
namespace App\Page;

class Clock extends \Gt\Page\Logic {

public function go() {
    // Get the current time, and extract the hour:minute parts.
    $dateTime = new \DateTime();
    $hour = $dateTime->format("H");
    $minute = $dateTime->format("i");

    // Output the time to the page.
    $this->document->getElementById("hour")->textContent = $hour;
    $this->document->getElementById("minute")->textContent = $minute;
}

}#
```

The current Page Logic's `go()` function is called before the page renders, allowing you to manipulate the content of the Page View using DOM methods, as you would typically using JavaScript on the client-side.

All Page Logic files follow the same base template:

```php
<?php
namespace App\Page;
/* The root namespace, in this case "App", can be configured in the
 * config.ini file. After the root namespace comes the "Page" namespace,
 * followed by the directory the page is in. For example, src/Page/shop/item/banana.php
 * will have the namespace App\Page\Shop\Item.
 */

class PageName extends \Gt\Page\Logic {
/* The class name is the page name. Having a namespace relating to the directory
 * of the page, and a class name relating to the filename of the page means that
 * there can never be a clash between two Page Logic classes, even if multiple
 * pages have the same filename.
 */

public function go() {
    /* This is where your page's logic is executed. You can use any other methods
     * in the class as you want to add to the logic, or call application classes
     * stored in /src/Class.
     *
     * The base "Logic" class defines the object properties available within the
     * class, such as document, api, template, tool, etc.
     */
}

}# // This is the closing brace to the class (see coding guidelines for more info).
```