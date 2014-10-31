Static files, for the purposes of this documentation, are files that are publicly accessed through the browser. They are typically client-side files such as JavaScript and StyleSheets, font files, images, or any other downloadable file. Even though certain client-side files are pre-processed in PHP, such as SCSS files, we will still call them static in this page for simplicity's sake.

There are three directories within your application's `src/` directory where static files can be placed:

* The `src/Asset` directory - this is where any downloadable files will be stored, including any files referenced from your stylesheets, such as fonts and images. The Asset directory's contents are copied to the `www/` directory to be available to web browsers.
* The `src/Script` directory - this is where all client-side scripts are kept. Scripts within the Script directory can be treated differently than if they were just placed into the Asset directory. Any supported language that can be compiled to JavaScript can be written to this directory, without having to compile anything yourself. 

> To include static files in your project, use `<script>` and `<link>` tags as you would normally, even if the static file requires pre-processing.

Referencing an SCSS source file in your DOM head like this...

```html
  ...

<head>
  <link rel="stylesheet" href="/Style/MyCompiledStyle.scss />
</head>

  ...
```

... will compile the `MyCompiledStyle.scss` file to `MyCompiledStyle.css` and update the DOM head accordingly, using the [[Manifest]] object. The same rule applies to JavaScript.

For more information, read the [[Client side files]] page.

******

As a page request is made, the flow of decisions made by the `FileOrganiser` is as follows:

1) Does the `static-fingerprint` file exist?

* *Yes*? Go to step 2.
* *No*? Go to step 5.

2) Is the application in production mode?

* *Yes*? Go to step 8.
* *No*? Go to step 3.

3) Fingerprint the static source files.

4) Does the new fingerprint match the `static-fingerprint` file?

* *Yes*? Go to step 8.
* *No*? Go to step 5.

5) Purge all static files within the www directory.

6) Copy all static files from the src directory to the www directory.

7) Write a new `static-fingerprint` file.

8) Create a fingerprint of the DOM head's static file requirements.

9) Do the Style and Script directories exist within the www directory, with the current fingerprint?

* *Yes*? Done!
* *No*? Go to step 10.

10) Copy and compile the required files into the fingerprinted www directories.

*******

When your application's [[configuration file]] sets production to true, static files within the `src/` directory are not checked. *If the `static-fingerprint` file exists in production, it is assumed that all static files are valid*, removing the necessity to recursively hash directories on each request.