Graph API is for now very minimalist, and that was a choice. Better not implement too much before we exactly know what we want. Now that the standard library starts to be a bit more stuffed, let's think about how we can enhance this API.

## Goals

* Better developer experience.
* Define graphs with forks and joins in a few different ways:
  * Graph subclass ?
  * «bubble»
  * Factory
* Graph visualization (using graphviz).

## Example 1

![](https://g.gravizo.com/svg?digraph%20G%20{%20A%20-%3E%20B;%20B%20-%3E%20C;%20B%20-%3E%20D;%20C%20-%3E%20C1;%20D%20-%3E%20D1;%20})

### Current

.. code-block:: python

    import bonobo
    graph = bonobo.Graph()

    graph.add_chain(A, B, _name='trunk')
    graph.add_chain(C, C1, _input=B)
    graph.add_chain(D, D1, _input=B)

## Random notes and ideas

.. code-block:: python

    gf = GraphFactory()
    gf |= foo | bar | baz
    gf[foo] |= a | b | c

    graph = gf()

Operator ? Pipes, or plus, maybe some way to have a "pillar" of transformations


