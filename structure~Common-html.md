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

## Using @include to include other files' contents

Within any HTML PageView, the following syntax can be used to include text from an external file, usually still within the PageView directory tree.

```
@include(/Path/To/File.inc)
```

The whole text, staring from the `@` character and ending on the `)` character will be directly replaced with the contents of the referenced file.

The filepath can be relative to the currently requested PageView directory, or absolute to the root PageView directory. It is also possible to use the `..` mechanism to traverse through directories if required, subject to the constraints of your webserver. Note that no semicolon or quotes are used.

> This method of manipulating page contents is not recommended for building large pages or as a way of simplifying HTML files. The point in this feature is to allow externally included common content (such as a list of `<script>` resources, for example) without having to rely on any PHP code. If you find yourself using the @include method regularly, there is probably a better way to accomplish the task such as DOM manipulation, _Header and _Footer files, _Dynamic HTML or _Common PageCode.

***

This page shows how to re-use common snippets of HTML across multiple pages. In the next section, the same will be shown for code within PageCode classes.

[Next page - Common PageCode](structure~Common-PageCode)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)