This page is the command reference for the `gt` CLI. For the conceptual overview, see [[gt command overview]].

## Command reference structure

Each command below is listed with a short summary and the most common use case. The detailed help output from the command line remains the best source for the exact flags available in your installed version.

## Core commands

### `gt create`

Creates a new WebEngine project.

Typical use:

```bash
gt create my-app
```

### `gt run`

Starts the local development environment, including the server and any supporting watchers the project needs.

```bash
gt run
```

### `gt serve`

Starts only the local PHP development server.

```bash
gt serve
```

### `gt build`

Runs the build system once, or in watch mode if supported by the project's setup.

```bash
gt build
```

### `gt test`

Runs the project's test suite.

```bash
gt test
```

### `gt cron`

Runs the scheduled task watcher locally.

```bash
gt cron
```

### `gt deploy`

Work in progress.

*****

Check out the [[configuration reference]] page next.
