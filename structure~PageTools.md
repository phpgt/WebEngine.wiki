Within all applications a page's code is put inside individual PageCode classes, and is executed with the `go()` method. There comes a time when code within PageCode classes is required on other pages, or from within other applications. **A PageTool can be seen as a PageCode that is required by one or more applications, from multiple areas in code**, but can extend past the capabilities of a single `go()` method in PHP: PageTools can contain more PHP functionality, and they **can also encapsulate their own Database tables, JavaScript and StyleSheets**.

Just like a PageCode object executes from the `go()` method, so can a PageTool, which is triggered from within PageCode via the `$tool` wrapper.

> It is important to note the difference between PageCode and PageTool usage. While PageCode can be extracted and abstracted into _Common PageCode, PageTools can be seen as a more complete entity: a tool that has **completely self-contained** functionality.

## PageTool structure
Everything a PageTool does should be contained within its own subdirectory within a PageTool directory, but sometimes a PageTool is dependant upon another. These cases are rare, but possible, and should be clearly documented to show what other PageTools are required for the functionality.

A PageTool directory can exist within the Application Root, or the PHP.Gt Root directory. PageTools that are stored within the Application's directory structure are only accessible to the application itself, whereas PageTools that are stored within the PHP.Gt directory structure can be accessed by any application that is running on the same server.

It is also possible to override the behaviour of shared PageTools on a per-application level, as when accessing a PageTool through the `$tool` object, PHP.Gt will look for and load the files within the Application's directory structure first.

Within a PageTool directory, there must be a `ToolName.tool.php` file which contains the class definition which must be named `ToolName_PageTool` and extend the `PageTool` class. The PageTool must also implement the `go` method, taking the same four parameters as a PageCode. All other files that make up PageTools are optional.

If a PageTool requires access to a Database, it must contain the creation scripts and queries in its own subdirectory, so that no other tools or code can access the PageTool's tables. The same rule applies for PageTools that have client-side functionality: their JavaScript and StyleSheet files must be placed within their own Script and Style sub-directories.

## Directories
The following sub-directories within the PageTool's directory can be used to contain a PageTool's functionality:

* Database - all creation scripts and queries.
* Script - all JavaScript functionality.
* Style - all StyleSheets.
* Test - all unit tests.

### Self-contained database tables
Because the Database directory within a PageTool is always going to be specific to that PageTool, a Table Collection isn't required: All table creation scripts and queries are placed directly into the PageTool's Database directory, and access to the queries via the `$api` object is done by passing in `$this` as the TableCollection.

For example, a `Shop` PageTool could have an action query called `GetAllCategories`. The file would be placed in `ApplicationRoot/PageTool/Shop/Database/GetAllCategories.sql` and the query would be executed like this: `$api[$this]->getAllCategories();`.

### Self-contained client-side files
If a PageTool has JavaScript or StyleSheet files, these files have to be added to the DOM before it is rendered. There is an inbuilt method on the PageTool object called `clientSide()` which will copy any files within the `Script` and `Style` directories to the `www` directory and add the relevant `<script>` and `<link>` elements to the head of the DOM.

If your PageTool requires extra client-side functionality, such as having to check whether a certain font is already included before performing this step, a PageTool object can override the `clientSide()` method, perform its own functions, then call `parent::clientSide()` to complete the standard behaviour.

## Executing PageTools
PageTools can be executed from anywhere where the `$tool` object is present. This includes all PageCode and all other PageTool objects.

All public methods can be called as you would expect: `$tool["ToolName"]->methodName();`, but a special syntax is given to the `go()` method call, to allow the same references to be passed of the `$api`, `$dom`, `$template` and `$tool` objects. To call the `go()` method of a PageTool, actually call the `go` method on the `$tool` object itself, passing in the PageTool's name as the only parameter. For example: `$tool->go("ToolName");`

***

[Next page - Dynamic HTML](structure~Dynamic-html)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)