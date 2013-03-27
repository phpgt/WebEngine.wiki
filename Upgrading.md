PHP.Gt is hosted on Github, so upgrading is as simple as pulling a version of the code using git.

If you want to be always on the bleeding edge of features and bug-fixes, you can simply clone the master branch at the latest commit point, but that wouldn't be advised. **Things have been known to break**.

It is recommended that you only use the latest stable version. For a list of all version releases, view the [PHP.Gt tag list](https://github.com/g105b/PHP.Gt/tags).

Version numbers
===============
Version numbers are specified in [git tags](http://git-scm.com/book/en/Git-Basics-Tagging) given in the following format:

> vRelease.Beta.Alpha

So the first public release is

> v1.0.0

The first ever public beta (before v1 release) is

> v0.1.0

**Alpha versions** are a collection of minor related code changes. Their progress can be quantified, and a version increments when the whole collection is completed.

Between alpha versions, any point of the codebase can become unstable.

**Beta versions** are collections of alpha releases that create a substantial change to the functionality, or fix major problems with the codebase.

Between beta versions, only pre-defined areas of the codebase can become unstable, and no beta release should break functionality out of this area.

**Public versions** are finalised, finished and fully tested collections of beta updates. Public versions can only increment when there are **no known bugs** - future releases should not be fixes of public versions, but new features or improvements. 

***

[Next page - Creation of projects and files](https://github.com/g105b/PHP.Gt/wiki/projects-and-files)

[Back to documentation](https://github.com/g105b/PHP.Gt/wiki/Documentation)