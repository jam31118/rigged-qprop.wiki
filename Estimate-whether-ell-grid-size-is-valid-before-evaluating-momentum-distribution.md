Evaluating the momentum distribution requires some time. It is often consuming in both time and computing resources to do this evaluation even when the number of basis `ell-grid-size` for propagation wasn't big enough to get the valid one.

It is possible by plotting the dissipation rate per lm basis (i.e. spherical harmonic with lm index) as a function of time, which can be evaluated from the `tsurffpsi.raw` and `tsurff-dpsidr.raw` files.

In the below image, the first plot seems to have not enough `ell-grid-size=15` since the dissipation rate which is directly related to the probability flux is far from zero, thus contributing to the total momentum distribution, whereas the last plot seems corresponds to large enough `ell-grid-size=30`.

![dissip](https://github.com/jam31118/rigged-qprop/blob/master/img/wiki/dissip-lm-ExIR-1.00e13-from-ell-15-ell-30.png)