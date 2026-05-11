Binding is provided by DomTemplate, which is documented in more detail at https://www.php.gt/docs/DomTemplate/Home/.

Instead of building HTML strings in PHP and echoing them into the response, WebEngine pages usually bind data into an existing HTML document. That keeps the structure of the page in the view file and keeps the PHP concerned with data and behaviour rather than markup assembly.

## Basic binding concepts

The usual binding syntax is the `data-bind` attribute. It tells WebEngine which part of an element should receive a value.

For example:

```html
<h1 data-bind:text="title">Default title</h1>
<img data-bind:src="photoUrl" alt="" />
```

In page logic, we can then bind values such as `title` and `photoUrl` into the document.

Common binding targets include:

- `text` for text content
- `html` for raw HTML content
- `value` for form values
- normal attributes such as `src`, `href`, `class`, and `alt`

The default HTML content stays useful before binding happens, which makes the page easier to read while it is being designed.

## Binding different shapes of data

Binding can work with single values, associative arrays, ordinary objects, and mapped objects that describe how their data should appear in the page.

For lists and repeated structures, DomTemplate can clone and bind repeated elements from iterable data. That is what makes table rows, card lists, and repeated content blocks practical without hand-building every node in PHP.

The dedicated binding pages in the DomTemplate docs cover these in more detail:

- https://www.php.gt/docs/DomTemplate/Binding-basics/
- https://www.php.gt/docs/DomTemplate/Binding-lists/
- https://www.php.gt/docs/DomTemplate/Binding-objects/

## Page logic workflow

The usual flow is:

1. page logic gathers data
2. application classes shape or load that data
3. the document or part of the document receives the bound values

That keeps page logic thin. The page file knows what data the view needs, while the heavy lifting can stay in the rest of the application.

## Common patterns

Some very common binding patterns are:

- detail pages that bind a handful of fields
- tables and lists rendered from arrays or result sets
- conditional classes or attributes driven by boolean values

Whenever the page structure already exists in HTML and only the values change, binding is usually the cleanest approach.

*****

Now we know how to get data out of PHP and on to the page, read [[user input]] for information on how to get data back from the browser to PHP, or see how to perform [[DOM manipulation]] manually.
