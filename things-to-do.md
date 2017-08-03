- BlenderSciViz
  * https://github.com/zeffii/BlenderSciViz/blob/master/README.md

- Line Plots
  * https://juliaplots.github.io/tutorial/
```julia
x = 1:10; y = rand(10) # These are the plotting data
plot(x,y)
```

- Lorenz Attractor
  * https://juliaplots.github.io/
```julia
# initialize the attractor
n = 1500
dt = 0.02
σ, ρ, β = 10., 28., 8/3
x, y, z = 1., 1., 1.

# initialize a 3D plot with 1 empty series
plt = path3d(1, xlim=(-25,25), ylim=(-25,25), zlim=(0,50),
                xlab = "x", ylab = "y", zlab = "z",
                title = "Lorenz Attractor", marker = 1)

# build an animated gif, saving every 10th frame
@animate for i=1:n
    dx = σ*(y - x)     ; x += dt * dx
    dy = x*(ρ - z) - y ; y += dt * dy
    dz = x*y - β*z     ; z += dt * dz
    push!(plt, x, y, z)
end
```