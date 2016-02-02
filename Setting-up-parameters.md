This section contains information on how to setup an elastic parameter file ```file.nstokes```.

#####Parameter file

Boundary conditions, body forces, fluid and flow properties can be easily specified in a file associated with the problem to solve. The syntax is very simple: it is based on keywords and numerical values. The set of admissible keywords is the following: ```Dirichlet, Neumann, Slip, Tension, Gravity, Domain```. Keywords may be followed by an integer value indicating how many such conditions of this type will be supplied.
```
[Dirichlet]
nbc
{reference_i [vertex|edge|triangle] [f|v|n] {values}} i=1, abc

[Gravity]
gx gy gz

Domain
nbm
{label_i nu rho} i=1, nbm
```