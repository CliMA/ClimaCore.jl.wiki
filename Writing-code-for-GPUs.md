We aim for our models to run on GPUs. When writing code to run on GPUs, there are some patterns we should follow and anti-patterns we should avoid. This page is meant to document these for both new and existing developers of the CliMA codebase.

### Do *not* use `Ref` in broadcasted expressions

If you are using `Ref` to pass a constant to all the broadcasted calls, use a keyword argument instead.

Instead of:
```julia
func1(a, b) = a * b

A = [1, 2, 3]
B = 2

result = func1.(A, Ref(B))
```

```julia
func2(a; b) = a * b

A = [1, 2, 3]
B = 2

result = func2.(A; b = B)
```

### Do *not* use `Symbol`s in broadcasted expressions

### Do *not* use abstract types in structs

### Do *not* use `Function` in struct definition
Use `F <: Function` instead.

### Define `isbits` structs
When you define a new struct that doesn't contain `ClimaCore` objects, check that `isbits(A)` is `true`, where `A` is a typical instance of your struct.

### Do *not* use `mutable struct`s

### Use `SVector`s or `Tuple`s instead of `Vector`s or `Array`s

### Obtain `FT` from state or parameters

### Reduce allocations
- `collect` and `reshape` both explicitly allocate - avoid these
- Use `map` over initializing/accumulating loops when applicable, as in this case:

```julia
# this allocates -> this is bad
function foo(a)
	b = zeros(size(a))
	for i = 1:length(a)
		b[i]+=rand()
	end
	return b
end

# non-allocating, but still mutating
function foo!(a, b)
	for i = 1:length(a)
		b[i]+=rand()
	end
	return b
end

# stack-allocated, much better
foo(a) = map(a_i->rand(), a)
```

### Do *not* use `@assert`
Use `error` instead, and don't capture variables in the error message

### Use JET and `@allocated` tests for functions we expect to run on GPUs

### Do *not* use list comprehensions
E.g: `getproperty(dist, p) for p in params]`

### Do *not* use `@views`

### Do *not* use `Dict`s in kernels
`Dict`s are not allowed in CPU or GPU kernels. They can be replaced by custom structs or by `NamedTuple`s (which will keep track of all types).