# Adding persistent storage

Now we've seen how to produce barebones applications, we will concentrate on building a more complete and functional interactive application. This tutorial will build a quick but complete Todo List tool, utilising persistent storage to remember your users' Todos.

The todo list application will be intentionally simple: a minimal page with only the minimum functionality of creating, retrieving, updating and deleting.

## Step 1: Markup the page

A typical application design workflow will involve the creation of a mock-up HTML page containing dummy data, with stylesheets applied - so that's what we'll do first.

The tasks will need to be output into a list, so we will use a `<ul>` (unordered list) to contain the tasks, and each task will be contained within a `<li>` (list item). Inside the `<li>` will be a form for taking user input, and four user interface elements: 

 1. A text input box, for outputting and inputting the task name.
 2. An update button
 3. A delete button
 4. A "check" toggle button

Minimal markup:

```html
<ul>
    <li data-template="task">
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