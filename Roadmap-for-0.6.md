Roadmap (then changelog) for future 0.6 version (develop).

[Project changelog](http://docs.bonobo-project.org/en/latest/changelog.html) - [Issues](https://github.com/python-bonobo/bonobo/milestone/9)

* Fix the packaging mess : [[RFC] Packaging]
* Plugin API using events
* Event dispatcher in execution context
* "Flags" in return value (NOT_MODIFIED, APPEND, LOOPBACK, maybe CHANNEL(...)
* More work on "transformation factory" to make it more useable and document it

-> that was moved to own separate project, it is a bad idea to put such experimental code in the main package and we have much more urgent concerns.

* Maybe Retry/Timeout/etc. logic.


# 0.6 (develop)

## Error handling

* Sentry (and opbeat?) integrations
* Airflow integration (exception bubbling for example, cf discussion @kjam)

## Standard library

* xml, excel, geojson, etc.

## "Features"

* @Retry(n, exception_types=any)
* @Timeout(t)
* @Parallel(...) / non-fifo

## Transformation factory

* Define recipe for each target fields? aka TF(foo=lambda..., bar=lambda...)
* Documentation, guide, api stab.
* Schematizer ? Maybe it should be third party.

## Internals

* Refactoring of IOFORMAT, remove it alltogether?
* Configuration and environment: work with cw-andrews on this topic.
* Does that make sense to have synchronisation primitives???