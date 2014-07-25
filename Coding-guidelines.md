Naming classes and namespaces
-----------------------------
Every class's name is a [singular noun](https://en.wikipedia.org/wiki/Grammatical_number#Singular_versus_plural) that literally describes what it is or what it does.

The namespace classes are in follows the same rule. There is no requirement for class names to refer to the namespace they are contained within. 

### Examples
* The `StructuredData` namespace holds classes that represent a hierarchical set of data. Each structured data element is represented by a `Container` class, in which is stored one or more `Component` classes. These classes are used to serialise to JSON, XML, YAML or other structured data formats.
* The `Request` namespace contains classes directly relating to applications' HTTP requests. Within the namespace, a `HeaderList` class is used to parse the HTTP header fields (note that the class is not called `HeaderFields`, as that would break the singular noun rule).