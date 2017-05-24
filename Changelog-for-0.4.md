Changelog for future 0.4 version, under development.

* Project changelog: http://docs.bonobo-project.org/en/latest/changelog.html
* Issues: https://github.com/python-bonobo/bonobo/milestone/1

# 0.4 (under development)

https://github.com/python-bonobo/bonobo/milestone/1

On branch develop.

## New features

* [cli] Allow to run directories or modules using "bonobo run". (needs: tests, doc)
* [std] New PrettyPrinter and deprecate old crappy modules. (needs: more dev, tests, doc, deprecate old)
* [std] Transformation factory (#76). (https://github.com/hartym/bonobo/tree/transformation_factory)
* [std] XML readers and writers (#74). (https://github.com/hartym/bonobo/tree/feature/xmlhandlers)

## Internals

## Bugfixes

## Miscellaneous

* Better error display (329296c).
* Code sweeping (ecfdc81).

# Random notes & ideas

* ContextCurrifier -> ContextStack? Is there any way to use something like contextlib.ExitStack?
* Default HTTP service using requests? Ability to override, to use custom session, throttler, etc...
