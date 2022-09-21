This represents my understanding of the state of dimensions in aesara.

# Goals
Associating named and labeled dimensions with axis of a multidimensional array would result in the following benefits:
* Better human readability of results
* Better and more robust broadcasting

# Relevant links

* Current broadcasting in aesara is described in https://aesara.readthedocs.io/en/latest/tutorial/broadcasting.html
* @aseyboldt suggested adding dimension information in https://github.com/aesara-devs/aesara/discussions/1013
* Further discussion around dimensions occurred in https://github.com/aesara-devs/aesara/issues/1089
* Dimensions would constitute some form of type information on tensors, current type system described in https://aesara.readthedocs.io/en/latest/extending/type.html
* @brandonwillard suggests replacing current type system with python typing https://github.com/aesara-devs/aesara/issues/134
* Doing so would probably require Variadic Generics as introduced by https://peps.python.org/pep-0646/
* Numpy broadcasting rules are described in https://numpy.org/doc/stable/user/basics.broadcasting.html
* Xarray implements dimensions, see https://xarray-test.readthedocs.io/en/latest/data-structures.html
* These dimensions are used for broadcasting, see https://docs.xarray.dev/en/stable/generated/xarray.broadcast.html

# Current state of Aesara broadcasting

There exists a `BroadcastOp`. There are four different functions in this `Op` which perform broadcasting.
* `perform` relies on `np.broadcast_to` for its Python implementation, which in turn relies on `nd.nditer`
* `c_code` uses `NpyIter_AdvancedNew` which creates a C object which underlies `np.nditer`
* `make_node` ...
