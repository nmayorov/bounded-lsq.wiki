The least-squares algorithm from MINPACK wrapped by `scipy.optimize.leastsq` are very well designed and efficient. It's quite hard to reach their average performance (in terms of nfev) as they contain a lot of small witty tricks. So it's desirable to allow calling it from our general interface `least_squares`, let's call it 'lm' (Levenberg-Marquardt). But it comes with the cost of incompatibility and inconsistency.

My idea is to try unify algorithms as much as possible. I suggest to expose all common parameters to the interface and make usage of `options` almost unnecessary:

```Python
least_squares(fun, x0, jac='2-point', bounds=(-np.inf, np.inf), method='trf',
              ftol=EPS**0.5 xtol=EPS**0.5, gtol=EPS**0.5, max_nfev=None,
              scaling=None, diff_step=None, args=(), kwargs={}, options={})
```
Default parameters for `kwargs` and `options` might be `{}` or `None`. Either way is fine.

Here are some explanations: 

0. The signature of `fun`is `fun(x, *args, **kwargs)`. Ditto for `jac`, when it's a callable.
1. `jac='2-point'` suggests usage of 2-point numerical approximation of Jacobian, another options is '3-point'. For `leastsq` '3-point' and '2-point' will work the same way (perhaps with the warning about that). Allowed values are '2-point', '3-point' or a callable.
2. Broadcasting is allowed for bounds. You can use a single number to set all lower/upper bounds to the same number. Note, that `bounds=(-np.inf, np.inf)` falls within the standard bounds setting, it's not a special case.
3. `jac='2-point'` suggests usage of 2-point numerical approximation of Jacobian, another options is '3-point'. For `leastsq` '3-point' and '2-point' will work the same way (perhaps with the warning about that). Allowed values are '2-point', '3-point' or a callable.
4. `method='trf'`, other options are 'dogbox' and 'lm'. When we extend algorithms to work with sparse inputs, then we will introduce method selection logic and change default to `method=None` (as we decided not to use 'auto' word).
5. `max_nfev=None` suggests default value for each algorithm.
. `scaling=None` determines variables scaling. MINPACK calls this parameter as `diag`. If None then generally best strategy for scaling will be chosen: use Jacobian scaling in unbounded problems and don't use scaling in bounded problems (perhaps 'dogbox' can always use scaling). If `scaling='jac'` then Jacobian scaling will be forced. Other option is to pass array-like with positive elements. We decided that the `scaling` will have the same meaning in MINPACK and our algorithms.
6. `diff_step=None` determines step size selection for numerical differentiation, `None` suggests default automatic step selection. If we will agree on "Press rule" for calculation the actual step, then `diff_step` is a relative step size. MINPACK uses `epsfcn` and determines the step as `sqrt(epsfcn) * x`, so we just set `epsfcn=diff_step**2` when calling MINPACK. Setting both `diff_step` and `options[epsfcn]` is a TypeError.
7. `args`, `kwargs` - parameters passed to the `fun` and `jac`. Raise a warning that `leastsq` doesn't support `kwargs`.
8. `options` has limited usage to allow passing `factor` and `col_deriv` to `leastsq`. I consider to disable `col_deriv=1` as it will only complicate documentation without any benefits (just compute Jacobian in a normal way, please!) Not sure how to handle options already presented in parameters, it will cause an error. Probably we can rely on this error and that's all. `**options` are passed directly to the underlying solver. Unknown options or duplicate entries raise TypeErrors.
9. `bounds != (None,None)` and `method='lm'` raise a ValueError. This is a part of all preliminary checks `least_square` does.

Another point to consider is what `least_squares` returns. Obviously, we want it to return the same `OptimizeResult` object for all methods. Let's consider all fields we currently return in view whether we can return them in case of `method='lm'`:

1. `x` - returned by MINPACK.
2. `fun` (residuals) - returned by MINPACK.
3. `jac` - we can't compute it from MINPACK returns (Q matrix from QR factorization is missing). I think it's fine to just call `jac(x)` one more time.
4. `obj_value` - no problem to compute.
5. `optimality` - having `jac` and `fun` easy to compute.
6. `active_mask` - all zeros for unbounded problem.
7. `nfev`, `njev` - returned by MINPACK.
8. `nit` - not returned by MINPACK, set to -1 or None.
9. `status` - returned by MINPACK. We should translate it to one of the standard statuses returned by `least_squares`, it's not hard to do.
10. `success` - derived from status. I think we can drop `success` completely (or keep, not a big deal).
11. `message` - again return one of the standard unified messages based on status.

`leastsq` also returns the inverse of `J.T.dot(J)`. It is a covariance matrix of `x` in a linear approximation ``J*dx = dy``, assuming that `y` has identity covariance matrix (multiply it by `sigma**2` if all `y_i` have std of `sigma`). It's not connected to optimization algorithms and not always doable (consider big sparse matrices, which will appear here hopefully soon). So we can probably add this to `OptimizeResult` for MINPACK only (or not). The suggested name is `x_covariance`.