Roadmap (then changelog) for future 0.6 version (develop).

[Project changelog](http://docs.bonobo-project.org/en/latest/changelog.html) - [Issues](https://github.com/python-bonobo/bonobo/milestone/9)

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