Projects can be stored and served from anywhere on disk that you have access to. A common place to store your projects is in a 'Web' or 'Dev' directory within your user's home directory, i.e. `~/Web/YourProject`, so all your web projects can be stored along side each other. Where you choose to put your projects is up to you, but the structure of a project's internal files is very strict.

The most minimal project layout possible looks like this:

```
AppRoot
`---src
    `---Page
        `----index.html
```

Without an html file inside the `AppRoot/src/Page` directory, your project will not serve anything apart from a 404 error.

> Directories and files are case-insensitive, but the recommended approach is explained in the [[coding guidelines]].

A complex project that utilises all directories could look like this:

```
AppRoot
|---data
|   |---Shop
|   |   `---item-list.csv
|   `---Photo
|       |---001.jpg
|       |---002.jpg
|       `---003.jpg
|---src
|   |---Asset
|   |   |---Font
|   |   |   |---roboto.css
|   |   |   |---roboto.eot
|   |   |   |---roboto.ttf
|   |   |   `---roboto.woff
|   |   |---background.png
|   |   `---logo.svg
|   |---Page
|   |   |---admin
|   |   |   |---auth.html
|   |   |   |---auth.php
|   |   |   |---settings.html
|   |   |   `---settings.php
|   |   |---_common.php
|   |   |---_footer.html
|   |   |---_header.html
|   |   |---about.html
|   |   |---contact.html
|   |   |---index.html
|   |   |---shop.html
|   |   `---shop.php
|   |---Script
|   |   |---main.js
|   |   `---cart.js
|   `---Style
|       |---Component
|       |   |---header.scss
|       |   |---form.scss
|       |   `---shop-item.scss
|       |---_common.scss
|       |---_main.scss
|       |---_variables.scss
|       |---index.scss
|       |---contact.scss
|       `---shop.scss
`---test
|   |---Acceptance
|   |   |---Behat
|   |   |   `---FeatureContext.php
|   |   |---Features
|   |   |   |---buy-item.feature
|   |   |   |---contact-form.feature
|   |   |   `---navigation.feature
|   |   `---behat.yml
|   `---Unit
|       |---ContactForm.test.php
|       `---ShoppingCart.test.php
|---.travis.yml
|---bower.json
|---composer.json
|---config.ini
`---ReadMe.md
```