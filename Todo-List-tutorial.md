# Adding persistent storage

Now we've seen how to produce barebones applications, we will concentrate on building a more complete and functional interactive application. This tutorial will build a quick but complete Todo List tool, utilising persistent storage to remember your users' Todos.

The todo list application will be intentionally simple: a minimal page with only the minimum functionality of creating, retrieving, updating and deleting.

## Step 1: Design the application

Before we begin touching any code, it is a good idea to outline the scope of what this application should do, and how it should do it. A simple wireframe below can be used to explain the functionality required before any HTML is written:

```
+---------------------------------------------------+
|                                                   |
| +---+                                             |
| | ✔ |   code application               [Delete]   |
| +---+                                             |
| +---+                                             |
| | ✔ |   refactor code                  [Delete]   |
| +---+                                             |
| +---+                                             |
| |   |   expunge all                    [Delete]   |
| +---+                                             |
| +---+                                             |
| |   |   repeat                         [Delete]   |
| +---+                                             |
|        +-------------------------------+          |
|        |New task name...               [ Add  ]   |
|        +-------------------------------+          |
|                                                   |
+---------------------------------------------------+
```