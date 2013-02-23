Within certain applications it becomes impossible to provide a PageView for each requestable page. For example, when building a dynamic application such as a blog or photo gallery, where each article and photo will require a unique URL, it would be a bad idea to create a separate PageView for each article or photo.

Instead, a dynamic PageView can be used to provide a base markup that will be applied to all PageViews requested in or under the currently selected directory.

For example, a photo gallery could exist at `/Gallery.html`, and each photograph could have its own requestable PageView to provide links and more information on the image (e.g. `/Gallery/Funny+Cat.html`, `/Gallery/Snow.html`, `/Gallery/Pretty+Girl.html`).

To achieve this, a `_Dynamic.html` PageView file can be placed within the `/Gallery` directory, and this will cause all pages and sub-pages within the `/Gallery` directory to exist; their content being the same (provided by the dynamic file), allowing a (common PageCode)[common-pagecode] to inject content into each requested page. This means that *any* request will return `200 OK` (even if it is obviously not a real page, such as `/Gallery/A/Totally/Made/Up/Url.html`), so it will be the job of the common PageCode to check the requested URL and throw 404 errors where necessary.

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)