WebEngine is a static-first PHP toolkit for building web applications with HTML, PHP, and server-side DOM manipulation.

## Main purpose

In plain PHP projects it is very easy for one file to end up doing everything at once: read input, run business rules, talk to the database, output HTML, set cookies, redirect the browser, and so on. That is often fine at the very start of a project, but once a few pages and features are added it becomes difficult to follow what happens during a request.

WebEngine gives that work a more obvious shape. A page view holds the HTML, a matching page logic file can make it dynamic, and application classes can hold the behaviour that does the real work. The aim is not to hide the web behind lots of abstraction, but to let the structure of the application reflect the structure of the request.

That is why the framework stays close to the web platform. URLs are still important. HTML is still the response. Forms and links still matter. PHP is used where server-side logic is needed, but the page can begin life as a normal static document.

## How It Works

At the centre of WebEngine is the pairing of a page view and page logic. A file such as `page/about.html` is the page view. If the page needs behaviour, `page/about.php` can be added beside it. When the browser requests `/about`, WebEngine routes the request to those files automatically.

Inside the logic file, the page is made dynamic by working with the server-side document model rather than by echoing big strings of markup. Data can be bound into the document with DomTemplate. If you need lower-level control, the document can also be manipulated directly with the DOM API. The separate docs for that live at:

- https://www.php.gt/docs/DomTemplate/Home/
- https://www.php.gt/docs/Dom/Home/

## What WebEngine Includes

WebEngine brings together a collection of smaller PHP.GT packages and wires them into one request pipeline. That includes:

- routing and request handling
- page rendering for HTML and API responses
- DOM templating and server-side binding
- input, cookies, and sessions
- configuration loading
- database access
- a service container
- local server and build tooling
- command line helpers through `gt`

Because those parts are maintained as separate projects, the docs often link out when a subject deserves more detail than the WebEngine guide needs to carry. For example, the database library is documented at https://www.php.gt/docs/Database/Home/ and the service container is documented at https://www.php.gt/docs/ServiceContainer/Home/.

## Who is it for?

WebEngine suits developers who want to stay in control of the code in their application and be able to understand a page request by following ordinary files in a project. It is a good fit for server-rendered applications, internal tools, CRUD systems, dashboards, content-rich sites, and APIs that sit alongside HTML pages.

It can also suit projects that need richer browser behaviour, as long as the application still benefits from ordinary URLs, complete HTML responses, and progressive enhancement. That part of the story is covered later in [[Fluid user experience]].

*****

Learn about WebEngine's [[Core principals]], or go straight to the [[Quick start]].
