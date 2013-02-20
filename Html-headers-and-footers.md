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

