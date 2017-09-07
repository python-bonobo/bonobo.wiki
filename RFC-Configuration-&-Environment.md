Environment is the way to go for runtime configuration. Reading a value from environment is done using the standard os.environ.get("VARNAME", default_value). There is no way to "validate" those options yet, not sure about whether it's needed so for now, let's do nothing.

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

Resolution order (__future__)
=============================

args, shell, .env, default ??

Documentation
=============

This needs a complete documentation.