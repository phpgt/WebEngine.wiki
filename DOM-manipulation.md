WebEngine renders HTML by working with a real document model on the server. That means the page can be manipulated using familiar DOM ideas rather than only through string concatenation.

The DOM package itself is documented in more detail at https://www.php.gt/docs/Dom/Home/.

## Direct DOM manipulation vs. binding

Direct DOM manipulation is useful when you need to change the structure of the document, move nodes around, or work with a one-off element relationship.

Binding is usually cleaner when the structure is already present in HTML and you only need to fill in values. The two approaches work well together, but binding should usually be the default because it keeps the page view and the PHP more loosely coupled.

## Typical DOM tasks

Common tasks include:

- finding elements with IDs or selectors
- changing text or attributes
- inserting or removing nodes
- toggling classes and state

Those operations are all easier to reason about when we remember that the page is a document tree, not just a string of markup.

## Practical guidance

Prefer binding for routine content output. Reach for direct DOM manipulation when the page needs a structural change that binding alone does not express cleanly.

If you find the PHP constantly reaching deep into the document and touching lots of individual nodes, it is often a sign that some of that work should move back into the HTML through binding or components.

*****

See how [[binding data to the DOM]] can keep dynamic pages clean and maintainable.
