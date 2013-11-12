Within any website or application, it is possible to extract common areas of markup for re-use across multiple pages using [_Header and _Footer HTML files](structure~Common-html). This makes it possible to declare all `<link>` and `<script>` tags in one place, along with common elements like header bars, logos, menus and website footers.

However on larger projects it may become necessary to have multiple _Header and _Footer files - for example, you may have an admin area that is styled differently than the rest of the website, and sharing markup would not make sense.

As soon as you have more than one _Header file across the whole application, it becomes **necessary** to create a manifest file, due to the way client-side compilation works: if you have multiple _Header files that compile all their CSS into a single file for production, what happens when the _Header file's content changes? To avoid recompilation every time a different area of the website it requested, separate Manifests are created to describe the location and order of client-side resources.

## To create a manifest file
From within your DOM `<head>`, the manifest can be linked using a `<meta>` tag. The manifest simply needs to hold the manifest's ID in its value attribute. As an example:

`PageView/_Header.html`
```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Bob's online store</title>

    <meta name="manifest" value="StoreFront" />
</head>

<h1>Bob's online store</h1>
```

The manifest referenced in the example above is "StoreFront", and will place all client-side resources in the order they are defined within the StoreFront manifest file(s).

## Contents of a manifest file
The manifest files themselves are text files stored within the Script and Style directories. The file name of the manifest file is its name, suffixed with ".manifest", and the contents is a list of absolute paths on separate lines.

`/Style/StoreFront.manifest`
```
/Style/Main.css
/Style/Header.css
/Style/Footer.css
/Style/ContentArea.css
/Style/Checkout.css
```

When a manifest is declared in the DOM head, **at least one manifest file must exist** - either the Script manifest or the Style manifest (or both).

## Manifest Compilation
Now the application has at least one manifest, when each page is requested the client-side compilation will behave as usual, but instead of compiling to a single www/Script.js and www/Style.css, each individual manifest will compile to files named according to their manifest name e.g. www/StoreFront.js and www/StoreFront.css .

***

[Next page - Using PageTools](structure~PageTools)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)