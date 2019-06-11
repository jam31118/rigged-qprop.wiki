## Estimate whether `ell-grid-size` is valid before evaluating momentum distribution

Evaluating the momentum distribution requires some time. It is often consuming in both time and computing resources to do this evaluation even when the number of basis `ell-grid-size` for propagation wasn't big enough to get the valid one.

It is possible by plotting the dissipation rate per lm basis (i.e. spherical harmonic with lm index) as a function of time, which can be evaluated from the `tsurffpsi.raw` and `tsurff-dpsidr.raw` files.