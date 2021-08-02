# Pure Python vs JIT compiled

Independent of the backend, we want to offer a jitted mode to speedup the computation significantly. The model is an "algebraic Tensor" approach like JAX, TF, torch use it that runs the Python code fully but does not know the numerical (boolean) values of Tensors at compile time but connects them to a graph like structure.

A Python code compilation such as Numba does is explicitly not supported.

## What is jitted

The jit level is expected to be on the loss evaluation. This means that evaluating the loss should all be jittable. This includes every call to a model method such as `pdf`.

However, multiple loss evaluations are not expected to be jittable. In order to allow them to be jittable, a mechanics (using errors as control flow can be introduced.

### Model

Models are expected to perform their `pdf`, `sample` and `integrate` in full compiled mode. Their initialization _can_ be jittable (preferably).