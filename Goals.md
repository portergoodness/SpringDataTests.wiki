
Change repositories based on included implementations in the classpath without changing business logic.  No config changes either.

The JPA module should contain all JPA specific dependencies and house its own configuration.  Each repository should have its own module so that they can be used alone.  If a repository for one data object has a dependency on another, consider putting implementations for both repositories in the same module.

Another goal is to play with security.  Different repos may or may not use/support different security methods. One my just want a token to pass on to http requests, another may do actual data filtering post-query.  How do we keep repositories separated from security infrastructure when they may be very tied together?

Paging is something to consider.  The apis should may want to support paging, but do we reuse the paging concepts in Spring Data or do we create a framework agnostic interface? If the project wasn't using Spring Data at all, would we want Spring Data dependencies?