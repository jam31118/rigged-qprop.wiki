`ell-grid-size`

check whether current `ell-grid-size` is proper
one of the method is to check the spectrum for each basis.
\int|\phi_{lm}(r)|^2 is negligibly small for high `l` ~ `ell-grid-size`
then, it may be thought as ..

but this behavior can also changes as some other parameters changes thus checking this ell-spectrum for several combination of other parameters should also be checked.


once you find a proper ell-grid-size for a certain intensity value

other ell for other intensity values can may be determined by linearly (not sq. or in other way) extrapolating with some proper slope.

### High intensity requires relatively large number of `ell-grid-size`
It is because ..

simple analogy .. higher energy states have more nodes in wavefunction in position space. spherical harmonics with lower angular quantum number doesn't have much nodes, thus cannot span the wavefunction accurately. -> This argument needs to be verified.

(derivation -- present formula of unbound energy eigenstates and calculate the spectrum of spherical harmonics to span the energy eigenstate -- conjecture: higher energy eigenstates tends to have spectrum with higher angular quantum number)

### Finding `ell-grid-size` for high intensity for elliptical case
Finding `ell-grid-size` requires several calculations with different parameters such as `ell-grid-size`.
However, since the calculation for elliptical case is expensive, it is time-consuming to find it.
In this case, using linear case with same intensity may boost the procedure.
Estimating `ell-grid-size` in linear case and find tune in  elliptical cases can reduce the overall time.

(Add examples)

### Plot dissipation rate per lm may indicates the validity of `ell-grid-size`

Let's see an example for the dissipation rate for each lm-basis vector along time.
The calculation was performed for two-color counter-rotating pulse.

(image 'dissipation-rate-per-lm-along-time-for-home-ell-32-m--1-pmin-0.1-blue-2.0e13-R-300-deltar-0.025-seems-good')


### Grid points beyond `R-tsurff`
Especially for strong field, the absorbing potential (the imaginary potential), shouldn't absorb the state function during the field is on. Thus, checking convergence of photoelectric spectra with respect to the number of grid points beyond `R-tsurff` and before the imaginary potential starts is crucial.

(Add examples)


### Setting proper `pot-cutoff`
For states with high principle quantum number, larger `pot-cutoff` is inevitable.
At least the initial energy cannot be produced properly without big enough parameter.

(example)


### Finding proper `delta-r` and `delta-t` is a MUST.

For example, when you want to build a state with high principle quantum number, you need to reduce each grid spacing `delta` to get a satisfied accuracy.

(example)


### `expansion-scheme`

Compare both the number of angles of momentum evaluation points in k-space, i.e. `num-theta-surff` and `num-phi-surff` and the number of radial functions, i.e. `ell-grid-size` for linearly polarized case and `ell-grid-size` * `ell-grid-size` for elliptically polarized case.

If the former is larger than the former (not in numerically exact sense; but there seems to exist tendency), use `expansion-scheme = 1`, otherwise, use `expansion-scheme = 2`.

If you want to get nice resolution in photoelectron momentum spectra with reasonable number of radial functions, it is recommended to use `expansion-scheme = 2`, which is less sensitive to the number of angles of momentum evaluation points in k-space, in terms of the computation time.


### Determining `delta-r` in terms of GPU computing performance
In order to get better performance, the number of radial grid points should be a power of 2. `delta-r` should be adjusted to achieve this condition.
