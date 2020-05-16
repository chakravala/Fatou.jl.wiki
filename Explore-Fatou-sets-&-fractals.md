# What is `Fatou`

[![Build Status](https://travis-ci.org/chakravala/Fatou.jl.svg?branch=master)](https://travis-ci.org/chakravala/Fatou.jl) [![Build status](https://ci.appveyor.com/api/projects/status/mdathjmu7jg57u77?svg=true)](https://ci.appveyor.com/project/chakravala/fatou-jl) [![Coverage Status](https://coveralls.io/repos/github/chakravala/Fatou.jl/badge.svg?branch=master)](https://coveralls.io/github/chakravala/Fatou.jl?branch=master) [![codecov.io](http://codecov.io/github/chakravala/Fatou.jl/coverage.svg?branch=master)](http://codecov.io/github/chakravala/Fatou.jl?branch=master)

Julia package for Fatou sets. Install using `Pkg.add("Fatou")` in Julia. See [Explore Fatou sets & Fractals](https://github.com/chakravala/Fatou.jl/wiki/Explore-Fatou-sets-&-fractals) in Wiki for detailed *examples*. This package provides: `fatou`, `juliafill`, `mandelbrot`, `newton`, `basin`, `plot`, and `orbit`; along with various internal functionality using `Reduce` and Julia expressions to help compute `Fatou.FilledSet` efficiently. Full documentation is included. The `fatou` function can be applied to a `Fatou.Define` object to produce a `Fatou.FilledSet`, which can then be passed as an argument to the `plot` function of `PyPlot`. Creation of `Fatou.Define` objects is done via passing a function expression (in variables `z`, `c`) and optional keyword arguments to `juliafill`, `mandelbrot`, and `newton`.

## Background

This package enables users of Julia lang to easily generate, explore, and share fractals of Julia, Mandelbrot, and Newton type. The name Fatou comes from the mathematician after whom the Fatou sets are named. Note that the Julia language is not named after the mathematician Julia after whom the Julia sets are named. This is a mere coincidence.

**Definition** *(Julia set)*: For any holomorphic function on a complex plane, the boundary of the set of points whose result diverges when function is iteratively evaluated at points.

**Definition** *(Fatou set)*: The Julia set’s complement is the set of fixed limit points from holomorphic recursion.

**Definition** *(Mandelbrot set)*: The set of points on a complex parameter space for which the holomorphic recursion does not go to infinity from a common starting point `z0`.

**Definition** *(Newton fractal)*: The Julia/Fatou set obtained from the recursion of the Newton method `z↦z−m⋅f(z)/f′(z)` applied to a holomorphic function.

The package has essentially two different plotting modes controlled by the `iter` boolean keyword, which toggles whether to color the image by iteration count or whether to use a default (or custom) limit-value coloring function.

The number of Julia threads available is detected at the startup and is reported it back. When a specified Fatou set is computed, multi-threading is used to compute the pixels.
Since each pixel is independent of any other pixel, it doesn’t matter in what order or on how many threads it is computed, the more you use the faster it is.
The environment variable `JULIA_NUM_THREADS` is used to enable multi-threading for more than 1 thread.

Please share your favorite fractals as `Fatou` snippet in the [discussion thread](https://discourse.julialang.org/t/ann-fatou-jl-easily-share-julia-fractals)!

## Example details & plotting

`Fatou.Define` provides the following optional keyword arguments:

```Julia
Q::Expr 	= :(abs2(z)),           # escape criterion, (z, c) -> Q
C::Expr 	= :((angle(z)/(2π))*n^p)# coloring, (z, n=iter., p=exp.) -> C
∂    = π/2, # Array{Float64,1}      # Bounds, [x(a),x(b),y(a),y(b)]
n::Integer  = 176,                  # vertical grid points
N::Integer  = 35,                   # max. iterations
ϵ::Number   = 4,                    # basin ϵ-Limit criterion
iter::Bool  = false,                # toggle iteration mode
p::Number   = 0,                    # iteration color exponent
newt::Bool  = false,                # toggle Newton mode
m::Number   = 0,                    # Newton multiplicity factor
mandel::Bool= false,                # toggle Mandelbrot mode
seed::Number= 0.0+0.0im,            # Mandelbrot seed value
x0          = nothing,              # orbit starting point
orbit::Int  = 0,                    # orbit cobweb depth
depth::Int  = 1,                    # depth of function composition
cmap::String= ""                    # imshow color map
```

A Fatou set is a collection of complex valued orbits of an iterated function. To help illustrate this, an additional feature is a plot function designed to visualize real-valued-orbits.
`Fatou` can be initialized with `using Fatou, PyPlot` or `ImageInTerminal`.

When `using ImageInTerminal`, the display of a `Fatou.FilledSet` will be plotted automatically in the terminal.
The `orbit` method also has optional `UnicodePlots` compatibility.
Additional plotting support can be added via Pull-Request by adding another `Requires` script to the `__init__()` function definition.

**Basic Usage** (filled-in Julia set)

Another feature is a plot function designed to visualize real-valued-orbits. The following is a cobweb orbit plot of a function:

```Julia
juliafill(:(z^2-0.67),∂=[-1.25,1.5],x0=1.25,orbit=17,depth=3,n=147) |> orbit
```

![img/orbit.png](img/orbit.png)

With `fatou` and `plot` it is simple to display a filled in Julia set:

```Julia
c = -0.06 + 0.67im
nf = juliafill(:(z^2+$c),∂=[-1.5,1.5,-1,1],N=80,n=1501,cmap="gnuplot",iter=true)
plot(fatou(nf), bare=true)
```

![img/filled-julia.png](img/filled-julia.png)

It is also possible to switch to `mandelbrot` mode:

```Julia
mandelbrot(:(z^2+c),n=800,N=20,∂=[-1.91,0.51,-1.21,1.21],cmap="gist_earth") |> fatou |> plot
```

![img/mandelbrot.png](img/mandelbrot.png)

### Generalized Newton basin fractals

Another type are the Julia sets of the generalized Newton's method,

![img/nf1-orbit.png](http://latex.codecogs.com/svg.latex?z%20\mapsto%20z%20-%20m%20\frac{f(z)}{f%27(z)}.)

Consider the polynomial map `f = :(z^3-1)` with variable `m = 1`. To get a Julia function that applies the Newton method to this formula use `η = Fatou.newton_raphson(f,m)`. Repeated function composition converges towards cube-root of 1. For example,
```Julia
julia>  ξ = Fatou.funk(η); ζ = 2.1; [ξ(ζ,0), [Fatou.recomp(η,ζ,k) for k ∈ 2:4]...]
4-element Array{Float64,1}:
 1.47559
 1.13681
 1.01581
 1.00024
```

This package comes with a plot function designed to visualize real-valued-orbits. The following is a cobweb orbit plot of the function with the Newton method applied to it using

```Julia
newton(:(z^3-1),∂=[0.4,2.5],x0=2.1,orbit=4,depth=2,n=42) |> orbit
```

![img/nf1-orbit.png](img/nf1-orbit.png)

The set of points that are within an `ϵ` neighborhood of the roots `ri` of the function `f` is

![D0(ϵ)](http://latex.codecogs.com/svg.latex?D_0(\epsilon)%20=%20\left\\{%20z\in\mathbb{C}:%20\left|\\,z%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

`Fatou` also provides `basin` to display the the Newton / Fatou basins using set notation in LaTeX in `IJulia`.

```Julia
map(display,[basin(newton(:(z^3-1)),i) for i ∈ 1:3])
```

![D1(ϵ)](http://latex.codecogs.com/svg.latex?D_1(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

![D2(ϵ)](http://latex.codecogs.com/svg.latex?D_2(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{3}%20-%201}{3%20\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{2}}%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

![D3(ϵ)](http://latex.codecogs.com/svg.latex?D_3(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{\left(z%20-%20\frac{\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{3}%20-%201}{3%20\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{2}}%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{3}%20-%201}{3%20\left(z%20-%20\frac{\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{3}%20-%201}{3%20\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{2}}%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{2}}%20-%20\frac{\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{3}%20-%201}{3%20\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{2}}%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Now compute the Newton fractal Julia set for a function with annotated plot of root convergents (1):

```Julia
newton(:(z^3-1),ϵ=0.001,n=800,cmap="brg") |> fatou |> plot
```

![img/nf1-roots.png](img/nf1-roots.png)

Compute the Newton fractal Julia set for a function with annotated plot of iteration count:

```Julia
nf = newton(:(z^3-1),n=800,ϵ=0.1,N=25,iter=true,cmap="jet")
nf |> fatou |> plot
basin(nf,3)
```

![img/nf1-iter.png](img/nf1-iter.png)

![D3(ϵ)](http://latex.codecogs.com/svg.latex?D_3(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{\left(z%20-%20\frac{\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{3}%20-%201}{3%20\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{2}}%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{3}%20-%201}{3%20\left(z%20-%20\frac{\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{3}%20-%201}{3%20\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{2}}%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{2}}%20-%20\frac{\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{3}%20-%201}{3%20\left(z%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}\right)^{2}}%20-%20\frac{z^{3}%20-%201}{3%20z^{2}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Now change the multiplicity parameter m from 1 to 2 (2). # Repeated function composition produces further singularities:

```Julia
nf = newton(:(z^3-1),m=2,n=800,N=37,ϵ=0.27,iter=true,cmap="ocean",orbit=17,depth=3)
orbit(z->nf.F(z,0), [-π 2π -1],17,3,147); PyPlot.ylim(-2,7)
nf |> fatou |> plot
basin(nf,3)
```

![img/nf2-orbit.png](img/nf2-orbit.png)
![img/nf2-iter.png](img/nf2-iter.png)

![D3(ϵ)](http://latex.codecogs.com/svg.latex?D_3(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{2%20\left(z%20-%20\frac{2%20\left(z%20-%20\frac{2%20z^{3}%20-%202}{3%20z^{2}}\right)^{3}%20-%202}{3%20\left(z%20-%20\frac{2%20z^{3}%20-%202}{3%20z^{2}}\right)^{2}}%20-%20\frac{2%20z^{3}%20-%202}{3%20z^{2}}\right)^{3}%20-%202}{3%20\left(z%20-%20\frac{2%20\left(z%20-%20\frac{2%20z^{3}%20-%202}{3%20z^{2}}\right)^{3}%20-%202}{3%20\left(z%20-%20\frac{2%20z^{3}%20-%202}{3%20z^{2}}\right)^{2}}%20-%20\frac{2%20z^{3}%20-%202}{3%20z^{2}}\right)^{2}}%20-%20\frac{2%20\left(z%20-%20\frac{2%20z^{3}%20-%202}{3%20z^{2}}\right)^{3}%20-%202}{3%20\left(z%20-%20\frac{2%20z^{3}%20-%202}{3%20z^{2}}\right)^{2}}%20-%20\frac{2%20z^{3}%20-%202}{3%20z^{2}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Set multiplicity parameter to `m = -0.5` for this generalized Newton fractal (3):

```Julia
nf = newton(:(z^3-1),m=-0.5,n=800,N=10,cmap="hsv",x0=0.9,orbit=17,depth=4)
nf |> fatou |> plot
orbit(nf); PyPlot.ylim(-7,2)
```

![img/nf3-limit.png](img/nf3-limit.png)
![img/nf3-orbit.png](img/nf3-orbit.png)

Change polynomial function (4):

```Julia
nf = newton(:(z^3-2z-5),n=800,p=0.3,cmap="RdGy")
orbit(z->nf.F(z,0), [-1.5π π/2 0.2],27,2,147); PyPlot.ylim(-11,3)
nf |> fatou |> plot
basin(nf,2)
```

![img/nf4-orbit.png](img/nf4-orbit.png)
![img/nf4-roots.png](img/nf4-roots.png)

![D2(ϵ)](http://latex.codecogs.com/svg.latex?D_2(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{-%202%20z%20+%20\left(z%20-%20\frac{z^{3}%20-%202%20z%20-%205}{3%20z^{2}%20-%202}\right)^{3}%20-%205%20+%20\frac{2%20z^{3}%20-%204%20z%20-%2010}{3%20z^{2}%20-%202}}{3%20\left(z%20-%20\frac{z^{3}%20-%202%20z%20-%205}{3%20z^{2}%20-%202}\right)^{2}%20-%202}%20-%20\frac{z^{3}%20-%202%20z%20-%205}{3%20z^{2}%20-%202}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Generalized Newton fractal example (5):

```Julia
newton(:(z^2-1),m=1+1im,∂=π/2.4,n=800,N=10,cmap="hsv") |> fatou |> plot
```

![img/nf5-limit.png](img/nf5-limit.png)

Generalized Newton fractal example (6):

```Julia
newton(:(z^2-im),m=-0.5+2im,n=800,N=10,cmap="hsv") |> fatou |> plot
```

![img/nf6-limit.png](img/nf6-limit.png)

Generalized Newton fractal example (7):

```Julia
nf = newton(:(z^8-15z^4-16),m=1.5,∂=[-2π/3,0,-π/3,π/3],n=1501,N=17,cmap="gist_stern",x0=-1,orbit=17,depth=3)
nf |> orbit; PyPlot.ylim(-3,7)
nf |> fatou |> plot
basin(nf,1)
```
![img/nf7-orbit.png](img/nf7-orbit.png)
![img/nf7-limit.png](img/nf7-limit.png)

![D1(ϵ)](http://latex.codecogs.com/svg.latex?D_1(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{1.5%20z^{8}%20-%2075961.5}{8%20z^{7}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Generalized Newton fractal example (8):

```Julia
newton(:(z^8-15z^4-16),m=-0.5+2im,∂=[-2π/3,0,-π/3,π/3],n=500,N=10,cmap="hsv") |> fatou |> plot
```
![img/nf8-limit.png](img/nf8-limit.png)

Generalized Newton fractal example (9):

```Julia
nf=newton(:(sin(z)),m=1,∂=[-2π/3,-π/3,-π/6,π/6],n=800,N=17,iter=true,cmap="gist_earth",x0=-1.5,orbit=17,depth=3)
nf |> orbit; PyPlot.ylim(-30,30)
nf |> fatou |> plot
basin(nf,3)
```
![img/nf9-orbit.png](img/nf9-orbit.png)
![img/nf9-iter.png](img/nf9-iter.png)

![D3(ϵ)](http://latex.codecogs.com/svg.latex?D_3(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{\sin{\left%20(z%20\right%20)}}{\cos{\left%20(z%20\right%20)}}%20-%20\frac{\sin{\left%20(z%20-%20\frac{\sin{\left%20(z%20\right%20)}}{\cos{\left%20(z%20\right%20)}}%20\right%20)}}{\cos{\left%20(z%20-%20\frac{\sin{\left%20(z%20\right%20)}}{\cos{\left%20(z%20\right%20)}}%20\right%20)}}%20+%20\frac{\sin{\left%20(-%20z%20+%20\frac{\sin{\left%20(z%20\right%20)}}{\cos{\left%20(z%20\right%20)}}%20+%20\frac{\sin{\left%20(z%20-%20\frac{\sin{\left%20(z%20\right%20)}}{\cos{\left%20(z%20\right%20)}}%20\right%20)}}{\cos{\left%20(z%20-%20\frac{\sin{\left%20(z%20\right%20)}}{\cos{\left%20(z%20\right%20)}}%20\right%20)}}%20\right%20)}}{\cos{\left%20(-%20z%20+%20\frac{\sin{\left%20(z%20\right%20)}}{\cos{\left%20(z%20\right%20)}}%20+%20\frac{\sin{\left%20(z%20-%20\frac{\sin{\left%20(z%20\right%20)}}{\cos{\left%20(z%20\right%20)}}%20\right%20)}}{\cos{\left%20(z%20-%20\frac{\sin{\left%20(z%20\right%20)}}{\cos{\left%20(z%20\right%20)}}%20\right%20)}}%20\right%20)}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Generalized Newton fractal example (10):

```Julia
nf = newton(:(sin(z)-1),m=1-1im,∂=[-2π/3,-π/3,-π/6,π/6],n=800,N=33,iter=true,ϵ=0.05,cmap="cubehelix")
nf |> fatou |> plot
basin(nf,2)
```

![img/nf10-iter.png](img/nf10-iter.png)

![D2(ϵ)](http://latex.codecogs.com/svg.latex?D_2(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{1}{\cos{\left%20(z%20\right%20)}}%20\left(1%20+%20i\right)%20\left(\sin{\left%20(z%20\right%20)}%20-%201\right)%20-%20\frac{\left(1%20+%20i\right)%20\left(\sin{\left%20(z%20-%20\frac{1}{\cos{\left%20(z%20\right%20)}}%20\left(1%20+%20i\right)%20\left(\sin{\left%20(z%20\right%20)}%20-%201\right)%20\right%20)}%20-%201\right)}{\cos{\left%20(z%20-%20\frac{1}{\cos{\left%20(z%20\right%20)}}%20\left(1%20+%20i\right)%20\left(\sin{\left%20(z%20\right%20)}%20-%201\right)%20\right%20)}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Generalized Newton fractal example (11):

```Julia
nf = newton(:(z^6+z^3-1),m=(1-0.4im),∂=[-0.5,0.5,-1,0],n=800,N=33,ϵ=1e-7,
        p=0.7,cmap="YlGnBu",C="(-angle(z)/(2π))*n^e")
nf |> fatou |> plot
basin(nf,1)
```

![img/nf11-limit.png](img/nf11-limit.png)

![D1(ϵ)](http://latex.codecogs.com/svg.latex?D_1(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{\left(1.0%20+%200.4%20i\right)%20\left(z^{6}%20-%20z^{3}%20-%201\right)}{6%20z^{5}%20-%203%20z^{2}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Generalized Newton fractal example (12):

```Julia
newton(:(cos(z)-1),m=-0.5+2im,n=350,N=15,ϵ=0,cmap="hsv") |> fatou |> plot
```

![img/nf12-limit.png](img/nf12-limit.png)

```Julia
newton(:(cos(z)-1),m=0.5-2im,n=350,N=15,ϵ=0,cmap="hsv") |> fatou |> plot
```

![img/nf12-alt.png](img/nf12-alt.png)


Generalized Newton fractal example (13):

```Julia
nf = newton(:(cos(z)-1),m=1,∂=π,n=500,N=35,ϵ=0,cmap="YlGnBu",x0=-2,orbit=17,depth=3)
nf |> fatou |> plot
display(basin(nf,2))
orbit(nf); PyPlot.ylim(-5,1)
```

![img/nf13-roots.png](img/nf13-roots.png)

![D2(ϵ)](http://latex.codecogs.com/svg.latex?D_2(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20+%20\frac{\cos{\left%20(z%20\right%20)}%20-%201}{\sin{\left%20(z%20\right%20)}}%20+%20\frac{\cos{\left%20(z%20+%20\frac{\cos{\left%20(z%20\right%20)}%20-%201}{\sin{\left%20(z%20\right%20)}}%20\right%20)}%20-%201}{\sin{\left%20(z%20+%20\frac{\cos{\left%20(z%20\right%20)}%20-%201}{\sin{\left%20(z%20\right%20)}}%20\right%20)}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

![img/nf13-orbit.png](img/nf13-orbit.png)

Generalized Newton fractal example (14):

```Julia
nf = newton(:(z^5-3im*z^3-(5+2im)z^2+3z+1),m=1-0.24im,∂=2.0,n=800,ϵ=0.01,iter=true,N=27,cmap="brg") 
nf |> fatou |> plot
basin(nf,1)
```

![img/nf14-iter.png](img/nf14-iter.png)

![D1(ϵ)](http://latex.codecogs.com/svg.latex?D_1(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\frac{\left(1.0%20-%200.24%20i\right)%20\left(z^{5}%20-%203%20i%20z^{3}%20-%20z^{2}%20\left(5%20+%202%20i\right)%20+%203%20z%20+%201\right)}{5%20z^{4}%20-%209%20i%20z^{2}%20-%202%20z%20\left(5%20+%202%20i\right)%20+%203}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Generalized Newton fractal example (15):

```Julia
nf = newton(:(log(z)),m=1+1im,∂=2π,n=500,N=27,cmap="brg")
nf |> fatou |> plot
basin(nf,2)
```

![img/nf15-limit.png](img/nf15-limit.png)

![D1(ϵ)](http://latex.codecogs.com/svg.latex?D_1(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,-%20z%20\left(1%20-%20i\right)%20\log{\left%20(z%20\right%20)}%20+%20z%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Generalized Newton fractal example (16):

```Julia
nf = newton(:(z^(4.0+3.0im)-1),m=2.1,∂=π,n=500,N=27,cmap="terrain")
nf |> fatou |> plot
basin(nf,1)
```
![img/nf16-limit.png](img/nf16-limit.png)

![D1(ϵ)](http://latex.codecogs.com/svg.latex?D_1(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,-%20\frac{z%20z^{-4%20-%203%20i}}{4%20+%203%20i}%20\left(2.1%20z^{4%20+%203%20i}%20-%202.1\right)%20+%20z%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\,f(r_i)=0%20)\right\\})

Generalized Newton fractal example (17):

```Julia
nf = newton(:(e^z+1),m=1,∂=2π,n=800,iter=true,N=27,cmap="brg",x0=5,orbit=11,depth=3)
orbit(nf); PyPlot.ylim(-10,7)
nf |> fatou |> plot
basin(nf,2)
```

![D2(ϵ)](http://latex.codecogs.com/svg.latex?D_2(\epsilon)%20=%20\left\\{z\in\mathbb{C}:\left|\\,z%20-%20\left(e^{z}%20+%201\right)%20e^{-%20z}%20-%20\left(e^{z%20-%20\left(e^{z}%20+%201\right)%20e^{-%20z}}%20+%201\right)%20e^{-%20z%20+%20\left(e^{z}%20+%201\right)%20e^{-%20z}}%20-%20r_i\\,\right|%3C\epsilon,\\,\forall%20r_i(\\\,f(r_i)=0%20)\right\\})

![img/nf17-iter.png](img/nf17-iter.png)
![img/nf17-orbit.png](img/nf17-orbit.png)

### More orbit examples

Orbit example (1):

```Julia
juliafill("z*exp(1.5*(1-z^2/50))",∂=[0,15],x0=1,orbit=24) |> orbit
juliafill("z*exp(1.5*(1-z^2/50))",∂=[0,15],x0=0.1,orbit=10,depth=3) |> orbit
```

![/img/frac/o1-orbit.png](/img/frac/o1-orbit.png)
![/img/frac/o1-orbit2.png](/img/frac/o1-orbit2.png)

Orbit example (2):

```Julia
juliafill("z*exp(1.5*(1-z/50))",∂=[0,64],x0=1,orbit=10,depth=2) |> orbit
```
![/img/frac/o2-orbit.png](/img/frac/o2-orbit.png)

Orbit example (3):

```Julia
juliafill("z^2-1",∂=[-2,2],x0=0,orbit=10,depth=5) |> orbit
juliafill("z^2-1",∂=[-2,2],iter=true,n=800) |> fatou |> plot
```

![/img/frac/o3-orbit.png](/img/frac/o3-orbit.png)
![/img/frac/o3-iter.png](/img/frac/o3-iter.png)

Orbit example (4):

```Julia
juliafill("z^2+1.",∂=[-2,2],n=800,cmap="hsv") |> fatou |> plot
```

![/img/frac/o4-limit.png](/img/frac/o4-limit.png)

Orbit example (5):

```Julia
juliafill("cos(z)",∂=[0,2],x0=1.7,orbit=17,depth=3) |> orbit
juliafill("cos(z)",∂=[0.5,2],n=500) |> fatou |> plot
```

![/img/frac/o5-orbit.png](/img/frac/o5-orbit.png)
![/img/frac/o5-limit.png](/img/frac/o5-limit.png)

Orbit example (6):

```Julia
juliafill("z^2-1",∂=[-2,2],x0=sqrt(2),orbit=10,depth=5) |> orbit
juliafill("z^2-1",∂=[-2,2],cmap="hsv",n=800) |> fatou |> plot
```

![/img/frac/o6-orbit.png](/img/frac/o6-orbit.png)
![/img/frac/o6-limit.png](/img/frac/o6-limit.png)

Orbit example(7):

```Julia
juliafill("sin(z)",∂=[0,2],n=700) |> fatou |> plot
```

![/img/frac/o7-limit.png](/img/frac/o7-limit.png)

Orbit example (8):

```Julia
juliafill("z^2-z-4",∂=[-4,4],x0=0.99999999+sqrt(5),orbit=37,depth=3) |> orbit
juliafill("z^2-z-4",∂=[-3,3],n=500,cmap="gist_earth") |> fatou |> plot
newton("z^2-z-4",∂=[-4,0],n=700,cmap="RdGy",p=0.5) |> fatou |> plot
```

![/img/frac/o8-orbit.png](/img/frac/o8-orbit.png)
![/img/frac/o8-limit.png](/img/frac/o8-limit.png)
![/img/frac/o8-roots.png](/img/frac/o8-roots.png)

Orbit example (9):

```Julia
juliafill("(-3/2)*z^2+5z/2+1",∂=[-0.7,2.5],x0=0.001,orbit=37,depth=3) |> orbit
juliafill("(-3/2)*z^2+5z/2+1",∂=[-0.7,2.5],n=800,iter=true) |> fatou |> plot
```

![/img/frac/o9-orbit.png](/img/frac/o9-orbit.png)
![/img/frac/o9-iter.png](/img/frac/o9-iter.png)

Orbit example (10):

```Julia
juliafill("z^2-2",∂=[-2.5,2.5],x0=0.01,orbit=100) |> orbit
juliafill("z^2-2",∂=[-2.5,2.5],n=500,p=0.1,cmap="ocean") |> fatou |> plot
```

![/img/frac/o10-orbit.png](/img/frac/o10-orbit.png)
![/img/frac/o10-limit.png](/img/frac/o10-limit.png)

Orbit example (11):

```Julia
juliafill("2z%1",∂=[0,1],x0=0.3,orbit=70,depth=3) |> orbit
juliafill("2z%1",∂=[0,1],x0=1/9,orbit=70,depth=3) |> orbit
```

![/img/frac/o11-orbit-1.png](/img/frac/o11-orbit-1.png)
![/img/frac/o11-orbit-2.png](/img/frac/o11-orbit-2.png)

Orbit example (12):

```Julia
juliafill("z^3",∂=[0,2],n=500,cmap="ocean") |> fatou |> plot
```

![/img/frac/o12-limit.png](/img/frac/o12-limit.png)

Orbit example (13):

```Julia
juliafill("sqrt(z)",∂=[-3.2,6.4],cmap="ocean",n=500) |> fatou |> plot
```

![/img/frac/o13-limit.png](/img/frac/o13-limit.png)


Orbit example (14):

```Julia
juliafill("z^2+1",∂=[-2.5,2.5],n=500,cmap="nipy_spectral") |> fatou |> plot
```

![/img/frac/o14-limit.png](/img/frac/o14-limit.png)

Orbit example (15):

```Julia
juliafill("z^2-2",∂=[-2.5,2.5],n=500,cmap="nipy_spectral") |> fatou |> plot
```
![/img/frac/o15-limit.png](/img/frac/o15-limit.png)

Orbit example (16):

```Julia
juliafill("sin(2z)",∂=[-0.5pi,pi],x0=1.5,orbit=17,depth=4) |> orbit
juliafill("sin(2z)",∂=[-0.35pi,0.7pi],n=800,cmap="nipy_spectral") |> fatou |> plot
```

![/img/frac/o16-orbit.png](/img/frac/o16-orbit.png)
![/img/frac/o16-limit.png](/img/frac/o16-limit.png)

Orbit example (17):

```Julia
juliafill("3z+2",∂=[-pi,pi],n=500) |> fatou |> plot
```

![/img/frac/o17-limit.png](/img/frac/o17-limit.png)
