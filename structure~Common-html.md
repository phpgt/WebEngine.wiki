Within any website or application, it is possible to extract common areas of markup for re-use across multiple pages.

A simple website's home page could look like this, for example:

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8"/>
    <title>My Website!</title>
</head>
<body>
    <header>
        <nav>
            <ul>
                <li><a href="/">Homepage</a></li>
                <li><a href="/About.html">About</a></li>
                <li><a href="/Contact.html">Contact</a></li>
            </ul>
        </nav>
    </header>

    <h1>Welcome to my website!</h1>
    <p>Click the links in the list above.</p>

    <footer>
        <p>No rights reserved, you may steal this website.</p>
    </footer>
</body>
</html>
```

The above page example has a fair amount of markup that will be used across all pages of the site. The markup in question is the doctype declaration, head section, header and footer elements, and closing body and html tags.

The actual content, specific to the home page, is this:

```html
<h1>Welcome to my website!</h1>
<p>Click the links in the list above.</p>
```

Each page's markup becomes incredibly simple and easy to maintain when the leading and trailing common html is extracted.

Any content **above** the page's markup can be placed into a `_Header.html` file, and any content **below** the page's markup can be placed into a `_Footer.html` file, and placed into the same directory as the pages. _Header and _Footer files are totally optional, but will be included automatically if they exist in the correct location.

The content of the _Header and _Footer files does not need to be complete, valid HTML - for instance, it will be very common that in the _Header file, certain tags will be left unclosed (such as `<html>` and `<body>`, so they can be closed within the _Footer file, or within the PageView itself.

## Ignoring _Header and _Footer files
In some circumstances it may be required to override the HTML within _Header or _Footer files. To allow this, special comment tags can be included in the PageView to cancel the buffering of _Headers and _Footers.

Use `<!--ignore-header-->` to ignore all buffered content *above* the comment, and `<!--ignore-footer-->` to ignore all buffered content *below* the comment.

> Using this method is purely for one-off situations, and overuse will cause confusion within the application. If you find yourself using ignore-header/footer comments regularly, there is probably a better way of achieving what you are trying to do such as DOM manipulation, _Header and _Footer files, _Dynamic HTML or _Common PageCode.

## Sub-directories and _Header and _Footer files

PHP.Gt will look in the current requested PageView directory for either/both _Header and _Footer files, and if none is found, will continue searching up the directory structure until the root PageView directory is found. This means that the same _Header and _Footer file can be used across the whole directory structure by placing a single instance of each file within the root PageView directory.

If at any point down the directory hierarchy a _Header or _Footer is found, the **deepest** file will be preferred. As an example, look at this directory structure:

```
- PageView                     # The root PageView directory.
- - Directory
- - - SubDirectory
- - - - _Footer.html           # Provides an overridden footer for PageWithinSubdir.
- - - - PageWithinSubdir.html  # Uses header from PageView root.
- - - PageWithinDir.html
- - _Header.html               # Base header is used across all pages.
- - _Footer.html               # Base footer is used across all pages apart from PageWithinSubdir.
- - Page.html
```

## StyleSheet and JavaScript files in the `<head>`
It is regarded good practice to put all StyleSheets in the head element, so that the website's style is actually loaded in the browser before the page is rendered, but [there are arguments whether or not to always load JavaScript in the head](http://developer.yahoo.com/performance/rules.html#js_bottom).

Within PHP.Gt applications, it is good practice (but not enforced) to *put all StyleSheet and JavaScript files in the head element*, as this comes with many benefits:

* This ensures that your client-side assets are loaded once, and only once, for _all_ page requests.
* Multiple css and js files can be combined into one, and compiled/minified for smaller, obfuscated downloads.
* Server-side processing can be utilised - including Sass pre-processing and JavaScript requires.

[Read more about Sass usage here](clientside~Sass).

[Read more about JavaScript usage here](clientside~JavaScript).

***

This page shows how to re-use common snippets of HTML across multiple pages. In the next section, the same will be shown for code within PageCode classes.

[Next page - Common PageCode](structure~Common-PageCode)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)