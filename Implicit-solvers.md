Some very limited docs of the [linear solvers](https://diffeq.sciml.ai/dev/features/linear_nonlinear/).

Similarly, some docs for [`AbstractDiffEqOperator`s](https://diffeq.sciml.ai/dev/features/diffeq_operator/).

## Linear

e.g. as used by `Rosenbrock23`:

### Initialization
[`alg_cache`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/caches/rosenbrock_caches.jl#L57)

- `J,W = build_J_W(alg,u,uprev,p,t,dt,f,uEltypeNoUnits,Val(true))`
- `tf = TimeGradientWrapper(f,uprev,p)`
- `uf = UJacobianWrapper(f,t,p)`
- `alg.linsolve(Val{:init},uf,u)`
- `build_grad_config(alg,f,tf,du1,t)`
- `build_jac_config(alg,f,uf,du1,uprev,u,tmp,du2,Val(false))`

### Running

[`perform_step!`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/perform_step/rosenbrock_perform_step.jl#L26)
- `new_W = calc_rosenbrock_differentiation!(integrator, cache, γ, γ, repeat_step, false)`
- `calculate_residuals!`
- `cache.linsolve(vec(k₁), W, vec(linsolve_tmp), new_W, Pl=DiffEqBase.ScaleVector(weight, true), Pr=DiffEqBase.ScaleVector(weight, false), eltol=opts.reltol)`



### Running

## Nonlinear
e.g. as used by `SBDF` (which includes `IMEXEuler`)

### Initialization

1. [`OrdinaryDiffEq.alg_cache`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/caches/bdf_caches.jl#L96-L114)
  - `Val{true}` implies it operates in-place

2. Calls `build_nlsolver`, dispatching on `AbstractNLSolverAlgorithm` type: these are defined in DiffEqBase. e.g. [`NLNewton`](https://github.com/SciML/DiffEqBase.jl/blob/v6.67.0/src/nlsolve/type.jl#L58-L65), which would call [`build_nlsolver`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/nlsolve/utils.jl#L125-L196).

    a. [`nf = nlsolve_f(f, alg)`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/integrators/integrator_utils.jl#L390), which extracts the implicit part if using a `SplitFunction` 

    b. `SciMLBase.islinear(f)`: this appears to only be `true` if `f` (or `f.f1`) is an [`AbstractDiffEqOperator`](https://diffeq.sciml.ai/dev/features/diffeq_operator/) that `isconstant`? 
     - `isconstant(::DiffEqArrayOperator)` if it uses the default `update_func`

     - If so, then it sets `uf` and `jac_config` to `nothing`, and calls `linsolve(Val{:init},nf,u)`. Otherwise...

     - [`uf = build_uf(alg,nf,t,p,Val(true))`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/derivative_utils.jl#L599): returns a [`SciMLBase.UJacobianWrapper`](https://github.com/SciML/SciMLBase.jl/blob/v1.13.6/src/function_wrappers.jl#L9-L16), which captures the function, parameter and time, and can be called with just `(dest, src)` args (to make it easier to use the AD tools I assume?).

     - [`jac_config = build_jac_config(alg,nf,uf,du1,uprev,u,ztmp,dz)`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/derivative_wrappers.jl): I think it allocates the cache for forming the Jacobian matrix?

    c. [`build_J_W`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/derivative_utils.jl#L567-L597): 

     - [`islinearfunction(f, alg)`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/derivative_utils.jl#L344-L348): "return the tuple `(is_linear_wrt_odealg, islinearodefunction)`.": 2nd is true if `islinear(f)`, 1st if 2nd or `alg isa SplitAlgorithms` and `islinear(f.f1.f)`?

     - One of:

       - if `f.jac_prototype isa DiffEqBase.AbstractDiffEqLinearOperator`: `W = WOperator{IIP}(f, u, dt)`, `J = W.J`

          - [`WOperator`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/derivative_utils.jl#L156):

            > A linear operator that represents the W matrix of an ODEProblem, defined as
            > ```math
            > W = MM - \\gamma J
            > ```
            > or, if `transform=true`:
            > ```math
            > W = \\frac{1}{\\gamma}MM - J
            > ```


       - if `f.jac_prototype !== nothing`: `J = similar(f.jac_prototype)`; `W = similar(J)`

       - if `islin`: unwrap `f` if split; wrap in `DiffEqArrayOperator` to get `J`; `W = WOperator{IIP}(f.mass_matrix, dt, J, u)`

       - otherwise `J = ArrayInterface.zeromatrix(u)`; `W = similar(J)`.

     - Returns `J, W`

    d. `nlcache = NLNewtonConstantCache` object

    e. returns `NLSolver` object.

### Running

1. [`perform_step!`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/perform_step/bdf_perform_step.jl#L251):

2. [`nlsolve!`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/nlsolve/nlsolve.jl#L10)

  - [`update_W!`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/derivative_utils.jl#L536)
   - [`calc_W!`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/derivative_utils.jl#L422) with `transform=true`
     - if `DiffEqBase.has_Wfact_t(f)`
       - `set_W_γdt!(nlsolver, dtgamma)`
     - otherwise:
       - `do_newJW`
       - if `W isa WOperator`:
         - `DiffEqBase.update_coefficients!(W,uprev,p,t)`
       - otherwise
         - `calc_J!(J, integrator, lcache)` if `J` changed in `do_newJW`
         - `update_coefficients!(mass_matrix,uprev,p,t)`
         - `jacobian2W!(W, mass_matrix, dtgamma, J, W_transform)` if `W` changed in `do_newJW`
         - `set_new_W!(nlsolver, new_W)`
         - `set_W_γdt!(nlsolver, dtgamma)` if `W` changed in `do_newJW`

  - `initialize!(nlsolver, integrator)`
  - if `get_new_W!(nlsolver)`
    - `initial_η(nlsolver, integrator)`
  - `for iter in 1:maxiters`
    - [`compute_step!(nlsolver, integrator)`](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/nlsolve/newton.jl#L112)
      - [docstring](https://github.com/SciML/OrdinaryDiffEq.jl/blob/v5.59.1/src/nlsolve/newton.jl#L28-L49) references [research note](https://github.com/SciML/DiffEqDevMaterials/blob/master/newton/output/main.pdf)
      - evaluates `f`
      - if `W isa DiffEqBase.AbstractDiffEqLinearOperator`, calls `update_coefficients!(W, ustep, p, tstep)`
      - `linsolve(vec(dz), W, b, iter == 1 && new_W; Pl=DiffEqBase.ScaleVector(weight, true), Pr=DiffEqBase.ScaleVector(weight, false), reltol=reltol)`
      - checks residuals

    - check divergence
    - `apply_step!(nlsolver, integrator)`
    - check convergence
  - `postamble!(nlsolver, integrator)`