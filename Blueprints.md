Blueprints are starter projects for new WebEngine applications. They save setup time by giving us a project that already has some structure, layout, or example functionality in place.

## When to use blueprints

Blueprints are useful for:

- prototyping
- team-standard project setup
- starting from a proven application shape

They are not a replacement for understanding the framework. They are simply a faster starting point.

## Blueprint directory

The most familiar blueprints often overlap with the tutorial-style examples, such as the simple starter shapes used for early application work.

The live list of available blueprints is published at:

- https://www.php.gt/blueprints

Creating a project from one is done with `gt create`:

```bash
gt create my-app --blueprint blog
```

That accelerates the setup, but it is still worth understanding the file layout and page flow underneath.

*****

Let's check out the [[application architecture]] page to build readable and maintainable projects.
