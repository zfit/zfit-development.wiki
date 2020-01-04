## tf.function

`tf.function` caches a graph internally depending on the signature. For Python objects, this takes the hash and assumes they are immutable. Some objects, such as PDFs, are mutable though (e.g. `set_*_range`) and can invalidated a graph as the changes of the objects are not detected in the hash of the signature.

To force a retrace, a new `tf.function(py_func_here)` has to be made.

## zfit decorator `z.function`

An extra decorator, the `FunctionCacheRegistry` is created. It stores the signature and created functions in a `FunctionHolder` object, which keeps track of any changes in the signature objects, e.g. if they invalidated caches. The `FunctionHolder` uses the Python function as a hash (currently) and does equal comparison to check whether the signatures are equal.

If a change occurred that invalidates the graph, the `FuncionHolder` has an `is_valid` attribute, which renders to False, signaling that a retrace has to be forced.