Changelog for future 0.4 version, under development.

[Project changelog](http://docs.bonobo-project.org/en/latest/changelog.html) - [Issues](https://github.com/python-bonobo/bonobo/milestone/1)

# 0.4 (under development)

On branch develop.

## New features

* [cli] Allow to run directories or modules using "bonobo run". (needs: tests, doc)
* [cli] Bonobo version command now shows where the package is installed, and an optional "--all/-a" flag show all extensions in the same way. (#81, needs: tests, doc)
* [cli] Bonobo run flag "--install/-I" allow to pip install a requirements.txt file if run targets a directory. (#71, needs: tests, doc)
* [cli] Adds python logging facility configuration in bonobo cli commands.
* [config] `Exclusive(...)` context manager locks an object usage to one thread at a time. ([docs](http://docs-dev.bonobo-project.org/en/develop/guide/services.html#solving-concurrency-problems))
* [std] New PrettyPrinter and deprecate old crappy modules. (needs: more dev, tests, doc, deprecate old)
* [std] Transformation factory (#76). (https://github.com/hartym/bonobo/tree/transformation_factory)
* [std] XML readers and writers (#74). (https://github.com/hartym/bonobo/tree/feature/xmlhandlers)

## Internals

* [cli] ConsoleOutputPlugin now buffers stdout to avoid terminal conflicts.
* [core] New default input/output format of transformations should be kwargs-based, instead of first-argument based. The rationale behind this is that it does not make any sense to put a dict as the only argument of a transformation knowing that python has a well supported syntax to do so already. Of course, it may break some of your transformations but you can require the old behaviour by setting the IOFORMAT=arg0 environment variable.

## Bugfixes

* [jupyter] Fixes jupyter widget.

## Extensions

* First release officially supporting bonobo-docker extension. See https://www.bonobo-project.org/with/docker.
* Docker extension can be now installed using the "docker" extra on bonobo (`pip install bonobo[docker]`).
* Jupyter widget now displays the status in topological order, like console.

## Miscellaneous

* Better error display (329296c).
* Code sweeping (ecfdc81).

# Random notes & ideas

* ContextCurrifier -> ContextStack? Is there any way to use something like contextlib.ExitStack?
* Default HTTP service using requests? Ability to override, to use custom session, throttler, etc...
