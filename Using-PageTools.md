Within all applications a page's code is put inside individual PageCode classes, and is executed with the `go()` method. There comes a time when code within PageCode classes is required on other pages, or from within other applications. **A PageTool can be seen as a PageCode that is required by one or more applications, from multiple areas in code**, but can extend past the capabilities of a single `go()` method in PHP: PageTools can contain more PHP functionality, and they **can also encapsulate their own Database tables, JavaScript and StyleSheets**.

Just like a PageCode object executes from the `go()` method, so can a PageTool, which is triggered from within PageCode via the `$tool` wrapper.

> It is important to note the difference between PageCode and PageTool usage. While PageCode can be extracted and abstracted into _Common PageCode, PageTools can be seen as a more complete entity: a tool that is **completely self-contained**

***

[Next page - Dynamic HTML](dynamic-html)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)