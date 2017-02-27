# Standard transformation library

We need a complete "stdlib".

* Joins
* Splits
* Extract/Load from usual services
* Dictionary maps
* Outputs (console ...)

# Service registry and dependency injection

Graph elements (or data transformations) should be able to define what kind of dependencies they have, and let the execution context inject the real implementation.

* Databases
* Filesystems
* API-based services (and especially OAuth-orized services)
* HTTP client (with or without caching, and/or proxies)

# Threadsafe console handler

Printing to stdout/stderr have a few problems right now, especially if we're using a threaded strategy. Can we replace stdout/stderr by a buffer collection that outputs everything using a plugin?

# Standard project structure / initializer / updater

We need a way to create a standard ETL project, update it, and directives to structure projects in a coherent manner. There is already partial work using the optional edgy.project dependency today, that enables "bonobo init" command line task, but it's lacking explicit directives about how to structure things once you're there.
