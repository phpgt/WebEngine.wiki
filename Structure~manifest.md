Within any website or application, it is possible to extract common areas of markup for re-use across multiple pages using [_Header and _Footer HTML files](structure~Common-html). This makes it possible to declare all `<link>` and `<script>` tags in one place, along with common elements like header bars, logos, menus and website footers.

However on larger projects it may become necessary to have multiple _Header and _Footer files - for example, you may have an admin area that is styled differently than the rest of the website, and sharing markup over multiple files can soon get disorganised.

To help maintain client-side asset files (we're talking about Stylesheets and JavaScript files here), the Manifest is used to abstract away the complexity. **A Manifest represents the client-side files within the DOM head**, and is used to process, compile and serve the files through the browser efficiently.

>>>

As soon as you have more than one _Header file across the whole application, it becomes **necessary** to create a manifest file, due to the way client-side compilation works: if you have multiple _Header files that compile all their CSS/ JavaScript into a single file for production, each time a page with a different header is requested the file would be recompiled to match.  To avoid this, Manifests are created to describe the different configurations of client-side resources and PHP.Gt compiles each one once.

## To create a manifest file
From within your DOM `<head>`, the manifest can be linked using a `<meta>` tag. The manifest simply needs to hold the manifest's ID in its value attribute. As an example:

`PageView/_Header.html`
```html
<head>
    <!-- ...other html boilerplate... -->
    <meta name="manifest" content="StoreFront" />
</head>

<h1>Bob's online store</h1>
```

The manifest referenced in the example above is "StoreFront", and PHP.Gt will replace it with all client-side resources (in the order they are defined) from the StoreFront manifest file(s).

## Contents of a manifest file
The manifest files themselves are plain text files stored within the Script and Style directories. The file name of the manifest file is its name, suffixed with ".manifest", and the contents is a list of absolute paths (from the APPROOT) on separate lines:

`/Style/StoreFront.manifest`
```
# A comment (doesn't get passed through to the html)
/Style/Main.css
/Style/Header.css
/Style/Footer.css
/Style/ContentArea.css
/Style/Checkout.css
```

When a manifest is declared in the DOM head, **at least one manifest file must exist** - either the Script manifest or the Style manifest (or both).

## Manifest Compilation
Now the application has at least one manifest, if you enable client-side compilation, a Script and Style file will be created according to their manifest name e.g. www/StoreFront.js and www/StoreFront.css.  If it is not enabled, the individual client-side resources will remain separate and be injected into the `<head>`.

***

[Next page - Using PageTools](structure~PageTools)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)