
set
`initial-n`, `initial-ell`, `initial-m`
and
`ell-grid-size` larger than `initial-ell`

then use `find_zero.py`

(preparing ground state energy .. NIST, atomic unit conversion)
(usage)


# Rationale
It is highly recommended to perform this procedure, i.e. finding the parameter of effective Coulomb-like potential, for before every simulation, since otherwise an inaccurate potential can be used due to the wrong parameter for that potential that is mismatched with other parameter such as `delta-r`, `pot-cutoff` etc., and this may cause severe inaccuracy in the resulting photoelectron's momentum spectrum.



# Usage Example

Procedures for finding the right parameter for the effective potential is presented for given atomic species.

## Argon ground state

``` bash
python $QPROP_HOME/src/util/effpot/set-effective-potential-alpha.py $(cat $QPROP_HOME/src/util/energy-levels/ar-1.dat)
```
