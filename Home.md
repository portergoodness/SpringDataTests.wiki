Goals:

Change repositories based on included implementations in the classpath without changing business logic.  No config changes either.

The JPA module should contain all JPA specific dependencies and house its own configuration.  Each repository should have its own module so that they can be used alone.  If a repository for one data object has a dependency on another, consider putting implementations for both repositories in the same module.