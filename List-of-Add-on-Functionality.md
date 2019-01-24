## Automatic Gram-Schmidt orthogonalization 
This process is required for preparing a state with higher principle quantum number `n`.

It repeats imaginary propagation in a recursive sense along with orthonormalization to build higher energy eigenfunction from the ground eigenfunction.

Use `initial-n` parameter in `initial.param` to specify a principle quantum number `n` of the state you need.

- present examples .. even with figures of constructed higher states

## Generic vector potential systhesis without changing source code and associated compilation, purely controlled by parameters

- present examples

## Automatic search for effective potential parameter

See [[Using effective potential for single active electron approximation]] for detailed usage.

## (Explain Other added parameters)

## (bug-fixes)
- MPI - k - values

[This bug was reported](https://www.qtmps.physik.uni-rostock.de/forschung/qprop/history/)
and was reflected in `rigged-qprop`.

## Split-timestep
In order to fit in time limit per run (calculation) 
which may be imposed in shared high performance computer cluster,
the time-consuming single-core real propagation, `real-prop`,
can be splitted into multiple steps.

The wavefunction at each step is saved at the end. However, saved file format for the wavefunction is binary whereas the original `qprop` uses plain text format. The difference of these tow formats concerns how much data is lost during the file operations (save/load). When a wavefunction is saved in text format, each number in the wavefunction loses last few digits which results in the lost of accuracy of the calculation. Binary file, however, preserves every digits, thus yielding the same calculation result as one-step propagation.

The range of timestep to be propagated per run can be controlled by following parameters:
``` shell
start-time-index long VALUE   # index of first timestep 
num-time-index long VALUE   # number of timesteps to be propagated at this run
```
and these parameters should reside in `parameter.param` file.


## Paralleled Post Propagation

### Using CPU-only MPI
(to be explained)

### Using single GPU
(to be explained)


## To be developed
Several functionalities are going to be developed.

They can be found at [Issues Page](https://github.com/jam31118/rigged-qprop/issues).

