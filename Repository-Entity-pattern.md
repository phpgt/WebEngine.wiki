Larger WebEngine applications often benefit from a clearer separation between domain objects and persistence code. The repository and entity pattern is one way to achieve that.

It is an option, not a requirement.

## Entities

Entities are domain objects that represent real concepts in the application. They hold state, but they can also hold useful behaviour based on that state.

An entity might begin life looking a lot like a DTO, then gain richer getters or helper methods as the application grows. In PHP.GT ecosystems, entities can also expose bind-friendly behaviour through attributes such as `#[BindGetter]` where that is useful.

## Repositories

Repositories are the boundary for loading and saving those entities. They keep SQL and persistence concerns out of page logic and out of the entities themselves.

That means the page asks an application class for the thing it needs, the application class coordinates the repository, and the repository talks to the database.

An ORM can act as the repository layer, but it does not have to.

## How this fits in WebEngine applications

In a WebEngine project, page logic calls application classes. Application classes coordinate repositories and entities. Views receive bindable data rather than raw database rows everywhere.

That gives each layer a clearer responsibility and usually makes larger projects easier to change.

## Relationship to Orm

`Orm` is intended to support this style more directly in future, but it is still work in progress and is not part of the released documentation set yet.

For now, it is enough to understand the pattern even if the project is still using plain queries and manually shaped entities.
