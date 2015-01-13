Projects can be stored and served from anywhere on disk that you have access to. A common place to store your projects is in a 'Web' or 'Dev' directory within your user's home directory, i.e. `~/Web/YourProject`, so all your web projects can be stored along side each other. Where you choose to put your projects is up to you, but the structure of a project's internal files is very strict.

The most minimal project layout possible looks like this:

```
AppRoot
`---src
    `---Page
        `----index.html
```

Without an html file inside the `AppRoot/src/Page` directory, your project will not serve anything apart from a 404 error.

> Directories and files are case-insensitive, but the recommended approach is explained in the [[coding guidelines]]