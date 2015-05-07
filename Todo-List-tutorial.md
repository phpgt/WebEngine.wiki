# Adding persistent storage

Now we've seen how to produce barebones applications, we will concentrate on building a more complete and functional interactive application. This tutorial will build a quick but complete Todo List tool, utilising persistent storage to remember your users' Todos for when they return to the application.

The todo list application will be intentionally simple: a minimal page with only the minimum functionality of creating, retrieving, updating and deleting. An SQL database will not be used in this tutorial, rather a CSV file will be used as a Data Source.

> When creating relatively simple applications, a database isn't always necessary as the data source. Using flat files is much quicker to set up and, when done right, doesn't have any negative impacts in terms of security or speed.
>
> That being said, flat files are limited by design. As soon as an application requires concurrent access to a data source, or requires any sort of data manipulation, a database becomes a requirement.

## Step 1: Markup the page

A typical application design workflow will involve the creation of a mock-up HTML page containing dummy data, with stylesheets applied - so that's what we'll do first.

The tasks will need to be output into a list, so we will use a `<ul>` (unordered list) to contain the tasks, and each task will be contained within a `<li>` (list item). Inside the `<li>` will be a `<form>` for taking user input, and four user interface elements: 

 1. A text input box, for outputting and inputting the task names.
 2. An update button, for changing the task names.
 3. A delete button.
 4. A "check" toggle button.

Minimal markup:

`index.html`
```html
<!doctype html>
<meta charset="utf-8" />
<title>Todo list</title>

<header>
    <h1>
        <span>Todo list</span>
    </h1>
</header>

<ul>
    <li>
        <form method="post">
            <input class="index" type="hidden" name="index" />
            <input name="title" value="" />

            <button name="action" value="update">
                <span>Update</span>
            </button>

            <button name="action" value="delete">
                <span>Delete</span>
            </button>

            <button name="action" value="check">
                <span>Check</span>
            </button>
        </form>
    </li>
</ul>
```

> The order of the elements within the form is important to understand. As this application's primary action is to add tasks using the text input box, this should be possible by pressing the return key after typing the name of the task. Because there are multiple buttons in the form, the web browser will press the _first_ button when the enter key is pressed, therefore the primary _update_ button should appear first in the form.

![PHP.Gt todo list tutorial. Screenshot 1.](http://i.imgur.com/kBFzUWM.png)

## Step 2. Begin adding logic

If you look at the Page View we have just created, you will notice that in the form there are buttons, and each button has a `name` attribute of 'action', with the `value` attribute set to what the button's action is. Having all user actions sent to the Page Logic in this way means a simple and tidy approach can be used to switch between actions. In fact, we will use [PHP's `switch` statement](http://php.net/manual/en/control-structures.switch.php) for this:

`index.php`
```php
<?php
namespace App\Page;

class Index extends \Gt\Page\Logic {

public function go() {
    // TODO 1: Make $taskList read from a persistent data source.
    // (for now, just use an array).
    $taskList = [];

    // Handle user input first:
    if(isset($_POST["action"])) {
        switch($_POST["action"]) {
        case "add":
            // TODO 2: Implement add action.
            break;

        case "delete":
            // TODO 3: Implement delete action.
            break;

        case "update":
            // TODO 4: Implement update action.
            break;

        case "check":
            // TODO 5: Implement check action.
            break;
        }
    }

    // Output task list:
    foreach ($taskList as $i => $task) {
        // TODO 6: Output task to list on page.
    }

    // TODO 7: Output one extra empty task, for adding new ones.
}

}#
```

Handling user input first, before any other logic, is good practice as usually user input will affect the data or response output in some way. If user input was handled after the data was output, you may need to refresh the page to see the changes you have just made in the application.

After our `switch` statement, we have some placeholder logic for outputting the individual tasks. We will firstly output dummy data here.

## Step 3: Work with dummy data

At the `TODO 1` comment, we can create some dummy data to output to the list. Each element in the `$taskList` array will be an associative array with the `title` and `done` keys, so we can define some data without using a data source just yet.

Fill `$taskList` with some dummy data of your choice. For example:

```php
$taskList = [
    ["title" => "brew coffee",  "done" => true ],
    ["title" => "drink coffee", "done" => true ],
    ["title" => "code app",     "done" => false],
    ["title" => "profit",       "done" => false],
];
```

Remember the `<li>` element in the Page View? It has all the necessary child elements to be used for every task in the data list. This is known as [[templating]], and means that the markup you created containing the `<li>` can be re-used for every task in the data list. There are two supported mechanisms for extracting elements into templates, but the simplest is by adding the `data-template` attribute to any HTML element. Read more in the [[templating]] chapter.

To lift the `<li>` from the page and store it an a template, add the `data-template` attribute with a value of `task` (the template's name). Within your Page Logic you will then be able to obtain a copy of the original element by its template name.

```html
...

<ul>
    <li data-template="task">
        ...
```

Once the `<li>` has the `data-template` attribute it will be removed from the page. Refresh the browser now, and you'll see the `<li>` disappear.

To add the element back to the page within your Page Logic, you firstly obtain a reference to it using `$this->template->get("task")`, which returns a clone of the original element, then call the `insertTemplate()` function on it, which will attach it in place where it originally existed (although you could put it anywhere you wanted).

Within the `foreach` loop at the TODO 6 comment, we will firstly get the templated `<li>`, then output the task number and its title to the relevant `<input>` elements, mark the task as done or not, then finally add the templated element back onto the page.

```php
foreach ($taskList as $i => $task) {
    // Obtain a clone of the original <li>.
    $li = $this->template->get("task");
    // Output the task details:
    $li->querySelector(".index")->value = $i;
    $li->querySelector("input[name='title']")->value = $task["title"];

    // If the task is done, mark it as done on the page.
    if($task["done"]) {
        $li->classList->add("done");
        $li->querySelector("[value='check']")->textContent = "Uncheck";
    }

    // Add the template back to the page.
    $li->insertTemplate();
}
```

The dummy data in the $taskList array will now be output to the list on the page, but before we go any further, one last `<li>` needs to be added to the bottom of the list which will be used for adding new tasks.

After the `foreach` loop, we can output one last element. The `update` button can be renamed to `add`, and the text input box can be set to auto-focus.

```php
// Output 'add' row:
$li = $this->template->get("task");
$li->querySelector("button[value='update']")->value = "add";
$li->querySelector("input[name='title']")->setAttribute("autofocus", true);
$li->insertTemplate();
```

![PHP.Gt todo list tutorial. Screenshot 2.](http://i.imgur.com/Ljtzc7a.png)

## Step 4: Add some style

A simple SCSS file will be used to add some style to the application. SCSS is handled natively, without the need of third-party compilation software. All you need to start using SCSS is to add a `<link>` element as you would for normal CSS files.

```html
<link rel="stylesheet" href="/Style/tutorial-todo-list.scss" />
```

The styles added by the stylesheet will accomplish three main objectives:

1. Re-order the buttons, so the check-toggle button appears to the left of the list items.
2. Display icons instead of the full-text button descriptions.
3. Hide the buttons that are not in use.

As the contents of the stylesheet is purely for visual enhancement and not functionality, we won't go into the detail of the decisions behind the style, however the fully-commented stylesheet can be viewed [in the tutorial's git repository](https://github.com/BrightFlair/tutorial-todo-list/blob/master/src/Style/tutorial-todo-list.scss).

![PHP.Gt todo list tutorial. Screenshot 3.](http://i.imgur.com/6HRwQhO.png)

## Step 5: Use a real Data Source

When we refer to a Data Source, we are talking about any persistent data storage mechanism. There are many natively supported mechanisms, and you can define your own. If you were to want to add a database connection to store the todo items, you would need to run a MySQL server and connect to it using the MySQL Data Source, however the simplicity of this application does not require what an SQL database offers, so the `Csv` Data Source class will be used to store and manipulate tasks in a flat CSV file.

First, we need to instantiate the source, which in the case of a `Csv` DataSource represents a named subdirectory within your application's `data/` directory. Then, we can get a reference to a single `.csv` file by getting a "table".

Replace the dummy data with the following two lines:

```php
$data = new \Gt\Data\Source\Csv("todo-app");
$taskList = $data->getTable("taskList");
```

Refresh the page and you will see the dummy data disappear, but a blank CSV file will be created in your application's `data/` directory, so now we need to hook up the buttons in the forms to add and manipulate our own live data.

## Step 6: Add interactivity

The Data Store, or table, now represented by the `$taskList` object has the following functions available:

* `add()` - adds a new row, appending it to the CSV file.
* `get()` - gets an existing row, either by row index or iteratively (used by `foreach`).
* `updateRow()` - updates an existing row, either by row index or by matching ID field.
* `deleteRow()` - removes an existing row, either by row index or by reference.

There are other functions exposed on the `$taskList` object, but these four functions are all we need to fully complete our todo list application.

Rows from the data source are treated as [associative arrays](http://php.net/manual/en/language.types.array.php), where the key is the column name and the value is the field contents. To explain this best, let's have a look how the `add` case in our Page Logic should be implemented:

```php
case "add":
    $taskList->add([
        "done" => false,
        "title" => $_POST["title"],
        "dateTimeCreated" => date("Y-m-d H:i:s"),
    ]);
    break;
```

The title of the task is passed in via the [`$_POST`](http://php.net/manual/en/reserved.variables.post.php) global variable, which we can pass directly to the `add()` function of our `$taskList` object. `done` is set to `false`, so that newly created tasks aren't completed by default, and as a bit of useful information we save the current date-time string, to help adding extra functionality later if we want to.

Every task item in the list on the page has a hidden input field to indicate the task's index (its position in the list), so this value is also sent in the `$_POST` data. With it, we can easily delete a row:

```php
case "delete":
    $taskList->deleteRow($_POST["index"]);
    break;
```

Updating a row is simple as well:

```php
case "update":
$taskList->updateRow($_POST["index"], [
    "title" => $_POST["title"],
]);
break;
```

Finally, we need to handle the `check` action. This is the most complex action, as it requires a bit of logic in order to allow toggling the done state.

```php
case "check":
    // Get the task we are updating.
    $currentTask = $taskList->get($_POST["index"]);
    // Toggle the done field.
    $currentTask["done"] = !$currentTask["done"];
    // Update the row with toggled done field.
    $taskList->updateRow($_POST["index"], $currentTask);
    break;
```

We now have a fully working todo list that saves the tasks in a persistent data source.

![PHP.Gt todo list tutorial. Screencast of final product.](http://i.imgur.com/7WAPWhz.gif)

# Taking things further

The project as it stands would not be suitable for serving online to the world -- all users would be editing the same list, which would be confusing, and as flat files are not designed for concurrent access, the website would get slow if a lot of users were interacting with it at once.

Here are some ideas to improve the application:

* Use a [cookie](http://php.net/manual/en/features.cookies.php) to remember unique users, serving users their own individual todo lists.
* Implement a 'soft delete' or 'undo' feature to bring deleted todos back into the list.
* Implement task sorting, firstly using up/down buttons, then moving to drag-and-drop using JavaScript.
* Enhance the UI with CSS animations and JavaScript loading indicators.

This tutorial's completed code is hosted at http://github.com/BrightFlair/tutorial-todo-list - check out the simple example code, and also the [other branches of the repository](http://github.com/BrightFlair/tutorial-todo-list/branches) to see some different approaches.

Up next: [[Collaboration tool tutorial]]