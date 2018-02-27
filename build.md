### mac 
* build Python 3.6.2
```
$ ./configure --enable-framework=/usr/local/Frameworks
$ make
$ sudo make install
```

* build PyCall.jl
```julia-repl
julia> ENV["PYTHON"]="/usr/local/Frameworks/Python.framework/Versions/3.6/bin/python3.6"
julia> Pkg.build("PyCall")
```