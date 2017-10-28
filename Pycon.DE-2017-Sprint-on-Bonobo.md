There will be a Bonobo sprint on Saturday.

Here are a few things you can do here, and I'll be available for introduction, help, routing, assistance, ... anything (related... or not).

Ressources for the sprint
=========================

* Homepage: https://www.bonobo-project.org/
* Documentation: http://docs.bonobo-project.org/
* Repositories: https://github.com/python-bonobo/bonobo 
* Slack: https://bonobo-slack.herokuapp.com/
* Release mailing list: http://eepurl.com/cLG1AH

Bleeding edge install
=====================

To install the bleeding edge "develop" version, you can run:

.. code-block:: shell-session

    $ pip install -e git+https://github.com/python-bonobo/bonobo@develop#egg=bonobo

To work on the source code, it's better to clone the repository and use an editable package:

.. code-block:: shell-session

    $ git clone git@github.com:python-bonobo/bonobo.git --branch develop
    $ pip install --editable bonobo

What can you work on
====================

First, anybody, any level is welcome.

Don't think you do not have enough experience, that's just plain wrong.

Both very beginners, very experienced python enthusiasts and anyone in between (and even out of python world) are much welcome.

First steps
:::::::::::

Learning bonobo should take something around 15 to 30 minutes (and I'll help!). It's a very good opportunity to make contributions to the first steps documentation. There must be typos here, minor errors, maybe completely erroneous things (I hope not!). Let's go together through the tutorials and fix whatever is unclear or erroneous. Also, if you think there are missing parts, feel free to add!

Tutorial: http://docs.bonobo-project.org/en/master/tutorial/index.html

Using the library for public or private use cases
:::::::::::::::::::::::::::::::::::::::::::::::::

Best way to learn, after the first steps, is to actually try out and implement something. There are a lot of learnings to take from various people using the lib, please ask for assistance on anything, it will help building the best ETL for modern python!

Features and bugs
:::::::::::::::::

There are a lot of open features and bugs. Some of them are explicitely flagged as "easy" (github tag) to allow easier spotting of good candidates. Feature code and bug fixes should include documentation and tests.

Pointers
--------

* Features and bugs flagged as "easy": https://github.com/python-bonobo/bonobo/issues?q=is%3Aissue+is%3Aopen+label%3Aeasy
* Next milestone features and bugs (not everything will get implemented for 0.5, but that can be considered as the "ready" flag): https://github.com/python-bonobo/bonobo/milestone/8
* Feature requests and idea discussed here and there: https://github.com/python-bonobo/bonobo/wiki/Feature-Requests-and-Ideas

Other topics
::::::::::::

Code is not the only thing important. Actually, it may be the least important of the important things. Helping with documentation, presentation, explaining, spotting mistakes, etc. is of very high value.

You can bring some topics that we did not layout yet, that would be usefull for your own use cases, and discuss what can we do together.

Contribution guide
==================

http://docs.bonobo-project.org/en/latest/contribute/index.html

