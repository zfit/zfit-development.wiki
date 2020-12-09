# Integration

When `integrate` is invoked, as for any method, the private corresponding method `_integrate` is invoked (which usually is empty).

Then the automatic algorithm is invoked. This first tries to integrate analytically by calling the `analytic_integrate` method. If this is not available, an `AnalyticIntegralNotImplementedError` (under `zfit.exception`) is raised and caught.

As a next step, the algorithm retrieves the available, partial integrals and looks for the _highest number of available integration dimensions_ and then orders by the priority. The idea is that a N dimensional integral is harder to solve than a N-1 dimensional. Then this is used for the integration, the other dimensions are integrated out numerically.

If no analytic integral is available, a pure numerical integration is used.

## Registering

Integrals can be registered to a class with `register_analytic_integral`. This needs a function with the signature of `limits, norm_range, params, model` (or `x, limits, norm_range, params, model` for a partial integral) and the limits to be integrated over.

The limits can be numerical, but rather are `zfit.Space.ANY_LOWER` or `zfit.Space.ANY_UPPER`.

An example can be found in the `custom_pdf_advanced` in the [examples](https://github.com/zfit/zfit/tree/develop/examples)