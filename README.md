# APISets

[![Build Status](https://github.com/Keno/APISets.jl/actions/workflows/CI.yml/badge.svg?branch=main)](https://github.com/Keno/APISets.jl/actions/workflows/CI.yml?query=branch%3Amain)

> [!WARNING]
> This package is an experimental preview of a mechanism that is currently
> being designed for Julia 1.14. The design (or even the existence of the feature
> at all are not finalized). It is being provided for design comments.

This is a utility package to help package authors declare and maintain (in
as backwards-compatible way as possible) the public APIs of their packages.

The core functionality is provided by the `@api` macro, which can be added to
the standard `export`, `public` (and `import` - see below) statements but
additionally allows specification of an API version.

## FAQ

1. Does this replace semantic versioning?

    No, this package is intended to make it easier for package authors to
    maintain semantic versioning guarantees for longer, even as they may want to
    change the semantics and behavior of their APIs.

2. Is using this package mandatory?

    No, the existing `import/export` mechanism can be used as is.

3. I want to access private symbols of a package that were not declared to
   be part of the API.

    The private namespace of the module is available as `Foo._private.`. However,
    you may also want to ask the package author to add anything you need to the
    public API so it doesn't accidentally break in a future version.


## Pre 1.14 compatibility

This package depends on several new features introduced in Julia 1.14. The package
will attempt to emulate these on pre-1.14 versions of Julia. However, note that
Revise.jl does not understand the pre-1.14 version of this package and changes
to exports may not reflect.

### [compat] dependent loading

This package makes use of the Julia 1.14 compat-dependent loading feature
(https://github.com/JuliaLang/julia/pull/59995). If you are using Julia 1.14,
ordinary using statements will automatically behave as if they are versioned
according to the minimum `[compat]` declaration of the loader.

By default, the API set used by pre-1.14 versions of Julia will be the lowest
API version declared. However, this can be overriden by using the
```julia
@api default = v"4.0-whatever"
```

specification.

### `export as` syntax

The `export foo as bar` syntax used below is new in Julia 1.14. For compatibility
with previous versions, you may write:

```julia
@api v"1.0" export $(Expr(:as, :foo, :bar))
```

## API Evolution examples

### Adding a new name

To add a new name, simply add another export for it with the first API version
in which the new name should appear, e.g. if you're working on version 1.2, in
which you add `bar`, write:

```julia
@api v"1.1" export foo
@api v"1.2" export bar
```

> [!NOTE]
> You should not retroactively add `bar` to the `1.1` API set. There are two
> reasons for this:
>
>   1. The addition of a name can be breaking if another package also exports
>      (an incompatible definition of) the `bar` name - the resolution will
>      become ambiguous.
>   2. It would be confusing to have multiple versions declare incompatible
>      v"1.1" API sets.

### Deleting a name

Do delete a name, explicitly mark it as deleted - otherwise it will be inherited
from earlier versions:

```julia
@api v"1.1" export foo
# Foo was removed in 1.2
@api v"1.2" export _ as foo
```

### Renaming a name

Consider the following package:

```julia
hello() = println("Hello World")
@api v"1.0" export hello
```

Suppose you want to rename `hello` to `helloworld` for new versions of the API.
To do so, you should perform the rename in your package and then provide the
old name for older API sets.

```julia
helloworld() = println("Hello World")
@api v"1.0" export helloworld as hello
# v1.1 adds `helloworld` export, removes `hello`
@api v"1.1" export helloworld, _ as hello
```

#### Renaming a name with deprecation

To make things easier on your users, you may want to consider an intermediate
release that provides a deprecation warning:

```julia
helloworld() = println("Hello World")
@api v"1.0" export helloworld as hello
@api v"1.1" export helloworld
@api v"1.1" @deprecate_binding hello helloworld
@api v"1.2" export _ as hello
```

### Changing the behavior of an API

It is permissable to change the behavior of an API in a minor API version.
However, unless the change is a strict bug fix, you should provide an
implementation of the old behavior for the old API set. e.g. consider

```julia
module PhysicalConstants
    """
    The charge of an electron (in Coulombs).
    Source: https://physics.nist.gov/cuu/pdf/all_1998.pdf
    """
    const q = 1.602176462e-19
    @api v"1.0" export q
end
```

You may change this to

```julia
module PhysicalConstants
    const q1998 = 1.602176462e-19
    const q2010 = 1.602176565e-19
    const q     = 1.602176634e-19
    # Mesurements of q were measured with increasing accuracy, before being set
    # exactly by the 2019 redefinition of the ampere
    @api v"1.0" export q1998 as q
    @api v"1.1" export q2010 as q
    @api v"1.2" export          q
end
```

### Adding a new mandatory parameter to a function

Consider the function `inspect_io` that provides information about an IO object:
```julia
inspect_io(io::IO) = println("IO object of type", typeof(io))
@api v"1.0" export inspect_io
```

You may want to make it possible to customize the output stream. However, to
avoid confusion about which object is being printed to, you want want to make
the argument mandatory. This is permissible in minor API revions, but a
compatibility definition should be provided:

```julia
inspect_io(out::IO, io::IO) = println(out, "IO object of type", typeof(io))
old_inspect_io(io::IO) = inspect_io(stdout, io)
@api v"1.0" export old_inspect_io as inspect_io
@api v"1.1" export inspect_io
```

### Turning a positional parameter into a kwarg:

Basically the same as the previous example

```julia
mysort(a, reverse::Bool=true) = Base.sort(a, rev=reverse)
@api v"1.0" export mysort
```
becomes
```julia
mysort(a; reverse::Bool=true) = Base.sort(a, rev=reverse)
oldmysort(a, reverse::Bool=true) = mysort(a; reverse)
@api v"1.0" export oldmysort as mysort
@api v"1.1" export mysort
```

### Changing the signature of a function expected to be overloaded

This requires additional Base support - stay tuned.
