:Last-Modified: 7 oct 2017

TL;DR
=====

ETL jobs needs to be parametrizable by the end user.

* For the simplest needs, system environment is sufficient and one can read from `os.environ` (easy to do since 0.5).
* There may be a need for "validation". For example, a variable may be required (api key...) or needs to be an int (number of queries...). This is not yet possible but should enhance developper experience (target: future).
* There should be some possibilities to change the graph topography depending on configuration. For example, the "slack api" branch in the graph may be added only if SLACK_KEY is present.

Environment variables
=====================

Way to go for runtime configuration.

Reading a value from environment is done using the standard `os.getenv("VARNAME", default_value)`.

There is no way to "validate" those options yet, not sure about whether it's needed so for now, let's do nothing.

Resolution order
================

:Target-Version: 0.6?

First found used.

* `--env FOO=bar`
* .env
* `--env-file` (then in order of appearance if more than one `--env-file`)
* system environment
* default value (`os.getenv(..., default)`)

Maybe let's act like docker and not use system environment unless one says `--env SYSVAR`.

Overriding from shell
=====================

If you have a bash like shell, you can override variables in the shell.

    FOO=bar bonobo run ...

Overriding with arguments (__future__)
======================================

_Not implemented yet._

Some shells apparently make it harder to override env from the command line. Let's allow a flag to do that in a shell-agnostic way.

    bonobo run -e FOO=bar ...

Environment file  (__future__)
==============================

_Not implemented yet._

.env file should be possible


Documentation
=============

This needs a complete documentation.