Within all applications a page's code is put inside individual PageCode classes, and is executed with the `go()` method. There comes a time when code within PageCode classes is required on other pages, or from within other applications. **A PageTool can be seen as a PageCode that is required by one or more applications, from multiple areas in code**, but can extend past the capabilities of a single `go()` method in PHP: PageTools can contain more PHP functionality, and they **can also encapsulate their own Database tables, JavaScript and StyleSheets**.

Just like a PageCode object executes from the `go()` method, so can a PageTool, which is triggered from within PageCode via the `$tool` wrapper.

> It is important to note the difference between PageCode and PageTool usage. While PageCode can be extracted and abstracted into _Common PageCode, PageTools can be seen as a more complete entity: a tool that has **completely self-contained** functionality.

## PageTool structure
Everything a PageTool does should be contained within its own subdirectory within a PageTool directory, but sometimes a PageTool is dependant upon another. These cases are rare, but possible, and should be clearly documented to show what other PageTools are required for the functionality.

A PageTool directory can exist within the Application Root, or the PHP.Gt Root directory. PageTools that are stored within the Application's directory structure are only accessible to the application itself, whereas PageTools that are stored within the PHP.Gt directory structure can be accessed by any application that is running on the same server.

It is also possible to override the behaviour of shared PageTools on a per-application level, as when accessing a PageTool through the `$tool` object, PHP.Gt will look for and load the files within the Application's directory structure first.

Within a PageTool directory, there must be a `ToolName.tool.php` file which contains the class definition which must be named `ToolName_PageTool` and extend the `PageTool` class. The PageTool must also implement the `go` method, taking the same four parameters as a PageCode. All other files that make up PageTools are optional.

If a PageTool requires access to a Database, it must contain the creation scripts and queries in its own subdirectory, so that no other tools or code can access the PageTool's tables. The same rule applies for PageTools that have client-side functionality: their JavaScript and StyleSheet files must be placed within their own Script and Style sub-directories.

***

[Next page - Dynamic HTML](dynamic-html)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)