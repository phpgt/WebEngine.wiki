Static file mapping is enough for many pages, but real applications often need one page to handle many similar URIs. A blog article, product page, user profile, or category listing are all common examples.

> [!NOTE]
> You'll see the term "URI" used alongside "URL" and sometimes "URN" when reading web development documentation. There are nuanced differences, but in most everyday web development, these terms are used interchangeably.

## How dynamic routing works

WebEngine uses `@` markers in file and directory names to represent dynamic parts of the path.

For example:

- `page/blog/@slug.html`
- `page/shop/@category/@product.html`

If the browser requests `/blog/hello-world`, WebEngine can match that to `page/blog/@slug.html`. The same view and logic files can then be reused for every blog post.

`@@` is used for a deeper catch-all style of matching, where one dynamic part may represent more than one path segment. That is useful more rarely, but it allows broader matching when a single-segment `@name` route is not enough.

An example of catch-all dynamic matching could be `page/maps/address/@@address-parts.html`, that could provide a single page view for all URIs such as `/maps/england`, `/maps/england/east-midlands`, and `/maps/england/east-midlands/derby`.

The values captured from the path are made available through the `GT\Routing\Path\DynamicPath` object in page logic, so the application code can read values such as the current slug or category.

```php
use GT\Routing\Path\DynamicPath;

function go(DynamicPath $dynamicPath):void {
	$slug = $dynamicPath->get("slug");
	
	// ... load item from database using $slug
}
```

## Choosing good dynamic URIs

Good URIs are readable and stable. A path such as `/blog/hello-world` usually tells us more than `/post?id=42`, and it maps neatly to the file structure at the same time.

The URI is also part of the application's interface. Users bookmark it, share it, and rely on it when moving around the site. Keeping the path meaningful usually leads to clearer code as well. [Cool URIs don't change](https://www.w3.org/Provider/Style/URI)!

## Dynamic Pages and Page Logic

One dynamic page can serve many related requests. The matching page logic file can then use the captured path values to load the right data, handle 404s for missing records, and bind the correct content into the page.

That gives us reuse without giving up the file-based model. You can see this in action in the [[address book tutorial]].

*****

Let's move on to how page [[headers and footers]] can be added automatically, or jump ahead to [[page partials]].
