WebEngine expects a modern PHP environment with the usual extensions for DOM, JSON, and HTTP-related work. Local development and production do not need to be identical, but they do need to be close enough that behaviour stays predictable.

## Local development setup

For local work, you will usually want:

- PHP
- Composer
- the required PHP extensions
- the `gt` tooling

Once those are installed, verify them before starting a project:

```bash
php -v
composer --version
gt
```

From there, a project can be run with `gt run`, with `gt serve`, by using the PHP development server directly, or by setting up a local web server if you prefer to mirror production more closely.

## Environment pitfalls

The most common early problems are:

- missing extensions
- the wrong PHP version
- permission issues
- clashing local services on the same port

It is usually worth checking the PHP binary your shell is actually using, especially on machines with several PHP versions installed.

*****

For production applications, [[web servers]] are a requirement.
