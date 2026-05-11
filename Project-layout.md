WebEngine relies on an obvious project layout. That is one of the ways it keeps page routing and application structure easy to follow.

When a project grows, the directory structure should help answer simple questions such as where a page lives, where its logic lives, where a query belongs, and which files are public on the web.

## The Main Directories

The directories you will meet first are:

- `page/` for page views and their matching page logic files
- `class/` for application classes
- `query/` for SQL files
- `www/` for the public web root
- config files such as `config.ini`

The `page/`, `class/`, and `query/` directories are authored directly by you. The `www/` directory is for files that should actually be served by the web server. In many projects some of its contents are built or copied there by the build system rather than edited in place.

## How Requests Map Into the Project

When a browser requests a URL such as `/about`, WebEngine looks in the `page/` directory for the matching view and logic files. A route such as `/about` usually maps to files such as:

- `page/about.html`
- `page/about.php`

That same idea continues for nested paths. A request to `/account/settings` maps to the corresponding location under `page/`.

Static assets such as images, built CSS, and built JavaScript are served from `www/`, not from `page/`. That keeps the authored application files separate from the public web root.

## Layout as an Architectural Tool

This directory layout reinforces separation of concerns. Views stay in one place, application classes stay in another, and raw SQL can live in its own directory instead of being mixed through page logic.

It also helps with discoverability. If you know the URL, you can usually find the page files quickly. If you know the class name, you can usually find the class from its namespace. The layout is not only about tidiness; it helps you reason about the application as it changes.

*****

Learn how to [[Run an application]], or read about the [[request-response lifecycle]].
