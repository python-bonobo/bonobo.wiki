You're looking for the polished, user-friendly roadmap?

» https://www.bonobo-project.org/roadmap

## Standard transformation library

We need a complete "stdlib".

* Joins
* Splits
* Extract/Load from usual services
* Dictionary maps
* Outputs (console ...)

## Service registry and dependency injection

Graph elements (or data transformations) should be able to define what kind of dependencies they have, and let the execution context inject the real implementation.

* Databases
* Filesystems
* API-based services (and especially OAuth-orized services)
* HTTP client (with or without caching, and/or proxies)

## Threadsafe console handler

Printing to stdout/stderr have a few problems right now, especially if we're using a threaded strategy. Can we replace stdout/stderr by a buffer collection that outputs everything using a plugin?

## Standard project structure / initializer / updater

We need a way to create a standard ETL project, update it, and directives to structure projects in a coherent manner. There is already partial work using the optional edgy.project dependency today, that enables "bonobo init" command line task, but it's lacking explicit directives about how to structure things once you're there.

## Stable 1.0 class tree

A lot of things are "about correct" for 1.0, but class tree is not complete. We should define a 1.0 (as in semver major version 1) class tree and API.

* Graph
* Node
* Execution contexts (GraphExecutionContext, NodeExecutionContext, PluginExecutionContext, ...)
* Execution strategies (Naive, Pool, ThreadPool, ProcessPool, ...)
* Bags (Bag, ErrorBag, InheritingBag, ...)

## Support for coroutines for random order transformations.

Sometimes, input to output order does not really matter. Using an event loop and asynchronous functions would be a nice way to define that, as it allows a row to be slower to transform than the next, still not block the next one. Great use cases with http (or network) related transformations.

## Stable Context Processor API

Context Processors are currently a way to inject variables to a transformation, tied to an execution context. It keeps the transformations state-less, which is great, but maybe it's not easy enough to understand and use ? Let's think more about that.

## Helpers for IDEs

Can we better type hint things for editors like PyCharm ?

## Documentation and tutorials

Still a lot of things to do here for a 1.0 candidate.

## Annotations for type hinting and validation

As we're requiring python 3.5+, we can consider annotations are available whatever happens. It would be a great usage to use them to define input data validation (and output), while having better readability for transformations.

## Unrecoverable errors versus recoverable errors

For now, any exception happening stops the flow for the current row but let the transformation graph continue its execution with next row.

Sometimes, the error happening just means we won't be able to finish the transformation, and there should be a way to pass this message to the executor.

## Control flow

Can we return a token to say "I will ignore whatever you send me next, no need to compute more"? What side effect does that have (for example how to tell read and write apart, or check that nobody else use the read data before stopping the reader?)

Can we interrupt, serialize, resume, step-debug a transformation graph? 

## Configuration

Configurables should support positional arguments, and stdlib classes that have required, obvious kwargs should use it for those.

## Stream Processing vs Control Flow

Cases that CW Andrews pointed

How to "run(checkifnew,shouldexit,...actual processing...)"

For example: compare datetimes of two  files and return a Boolean for whether or not the second is newer than the first. Then you could have a should exit block which would gracefully exit if it receives a false, then one which takes a str and returns a str with certain characters replaced or removed.

## Documentation bits

The behaviour is “bonobo run” look for a graph instance in your file, and sets __name__ to something which is not __main__. So it takes this graph and run it. If you use inspect, same thing. Looks for the graph and generates .dot. The __main__ section is not required, but useful if you want to be able to run it using “raw” python interpreter.

Think of it like this : `bonobo run` in a shell does the same thing as `bonobo.run()` in a .py ; I try to avoid magic as much as possible but that sounded coherent to me. Probably I should look for some more explicit way to do it.

I’d say “drop the __main__ block and use bonobo cli” as the guideline, unless you want to integrate your etl jobs in another system

I note that it’s confusing, so I’ll probably drop all the __main__ blocks from the documentation and add a page about integration in other tools that will be the only reference to bonobo.run(). Thanks for that, never noticed it was confusing.
