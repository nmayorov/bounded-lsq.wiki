If we abandon the idea of wrapping `leastsq`, then we can expose all necessary parameters and describe them in a unified manner in a single docstring.

The suggested interface:

```Python
least_squares(fun, x0, jac='2-point', bounds=(-np.inf, np.inf),
              method='trf', ftol=EPS**0.5, xtol=EPS**0.5, gtol=EPS**0.5,
              max_nfev=None, scaling=1.0, diff_step=None, tr_solver=None,
              jac_sparsity=None, lsmr_options={}, args=(), kwargs={}):
```

New parameters here:

1. `tr_solver : {None, 'exact', 'lsmr'}`. Determines the trust-region subproblem solver. If `None` it is set to `'exact'` for dense Jacobian and `'lsmr'` for sparse (determined after the first call).
2. `jac_sparsity` : array_like or sparse matrix. Determines sparsity structure of Jacobian for faster finite differencing (if `jac` is not provided). If None then dense differencing will be used. If set, triggers `tr_solver` to be `lsmr` if it was `None` originally.
3. `lsmr_options` : dict. Keyword parameters passed to [lsmr](http://docs.scipy.org/doc/scipy-dev/reference/generated/scipy.sparse.linalg.lsmr.html#scipy.sparse.linalg.lsmr). Some options of `lsmr` shouldn't be changed usually, but I think it's fine to give the full access. It's reasonable to change this parameter to `lsmr_tol` (float), which affects `atol` and `btol`, but changing `maxiter` also can be useful (and even `damp`). I prefer `lsmr_options` dict.

Note that all parameters listed are relevant for both `'trf'` and `'dogbox'`.