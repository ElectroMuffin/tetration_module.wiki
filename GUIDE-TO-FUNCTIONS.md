This module is used for tetration, but you can't use it if you don't know how to!

# 1. tetrate (RECURSION)

This function is used to tetrate numbers recursively.

Recursive tetration is more useful to tetrate larger numbers

let's say you want to tetrate ³3 (3 tetrated by 3 (3^^3))

if you want to do this you are gonna need to type in:

`tetration.tetrate(3, 3)`

this runs the function, which works like this:

`def tetrate(num, tet_by):

    if tet_by == 1:

        return num

    else:

        return num ** tetrate(num, tet_by - 1)

this should give you the output `19683`

# 2. tetrate_iteration

This function is used to tetrate numbers iteratively

It does worse with larger numbers, but it's much simpler

To use this, you have to type in:

`tetration.tetrate(3, 3)`

It works like:

`def tetrate_iteration(num, tet_by):

    result = num

    while tet_by > 1:

        result = result ** num

        tet_by -= 1

    return result

It should work the same way.

And now you're educated!