WebEngine is an ergonomic toolkit for building web applications using HTML and PHP. It follows a static-first approach: page development begins using plain HTML files, with PHP introduced only when needed. Dynamic behaviour is handled through server-side DOM manipulation, mirroring well-known client-side techniques.

Web frameworks offer many features, but often come with steep learning curves or imposing rules. The motivation behind this project is the belief that what a framework can offer can be achieved by **eliminating code rather than adding more**.

The core concept behind WebEngine is that **applications start static first**, the simplest application consisting of a single file at `page/index.html` (see the [[Hello World tutorial]]).

A clean separation of concerns is promoted, as described in [[application architecture]], so that the business logic, page logic and any client side code can be written and maintained separately.

When a page is ready to be made dynamic, PHP files can be added with the same name as their HTML counterparts; `index.html` is powered by `index.php`, `about.html` is powered by `about.php`, etc. Read more about the relationship between [[Page Views]] and [[Page Logic]]. Dynamic pages are made possible by [[binding data to the DOM]], and [[dynamic URIs]] are made possible by the [router](routing-reference).

## Who is PHP.GT WebEngine for?

The overall aim throughout GT repositories is to provide an alternative, minimalistic approach to web development. If you're tired of working with the so called "full stack", there might be something of interest to you here.

All GT repositories are designed to be inclusive to novice developers. Each repository is designed to operate independently, allowing developers to leverage individual components without necessarily needing to adopt the entire framework or possess prior knowledge of WebEngine. This modular approach not only enhances flexibility but also promotes a more focused, purpose-driven development experience.

WebEngine itself provides a "batteries-included" default configuration and has an accessible entry point for beginners. However, its capabilities extend far beyond basic use-cases; WebEngine is robust enough to power large-scale, real-world applications serving millions of users.

## Main features

- List out each main feature and link to the relevant pages.
- Summarise file-based routing, separate page view and page logic, and server-side DOM binding.
- Position WebEngine as a toolkit that tries to remove framework ceremony.

### Separation of concerns

- WebEngine is broken down into separate repositories of functionality, all maintained separately.
- Link to GitHub org to see all repositories on one page.
- Explain how this promotes your applications to be developed in a clean and tidy way.

## How to Read These Docs

- Point out that the docs are designed to be read mostly in order.
- Explain when to jump to Reference.
- Explain when to use Further reading.

*****

Let's ask the question, [[What is WebEngine?|What is WebEngine]]"
