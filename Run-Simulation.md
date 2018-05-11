# Quick Start
As an example, let's run attoclock simulation.

First, after [[installation|Installation]], 
compile program, if you didn't yet.
``` shell
cd $QPROP_HOME/src/main && make
```
Then, run simulation:
``` shell
cd $QPROP_HOME/src/example/attoclock
$QPROP_HOME/bin/imag-prop  # prepare initial wave function
$QPROP_HOME/bin/real-prop  # propagate with laser
$QPROP_HOME/bin/eval-tsurff  # get photoelectron momentum spectrum
```

# Details
## Compiling simulation program (binary)
On above [Quick Start](#quick-start),
when you compile programs (binary files) by invoking `make`,
the generated binary files are put in `$QPROP_HOME/bin` directory.
When you see inside of the directory (by, e.g. `ls $QPROP_HOME/bin`),
you would see several files such as `imag-prop`, `real-prop`, `eval-tsurff` etc.
They are binary files for running simulation.

## Prepare a simulation directory
In this directory, files for input and output of the simulation
are placed. Input files are parameter files which configure the simulation,
and the output files are generated during the simulation.

## Configure simulation parameters
Configuring simulation can be done by editing parameter files.
There are three files for containing required parameters
and each parameter control how the simulation program behaves.
Detailed explanation for each parameter can be found at 
QPROP manuscript ([arXiv][qprop-2.0-manu-arxiv] or [journal][qprop-2.0-manu]).
In order to use extended functionality added in `rigged-qprop`,
you can consult with [[List of Add on Functionality]] page for 
description of those functions and their usage.

More detailed descriptions for determining each parameter, refer to '[[Configure each calculation parameters]]'

[qprop-2.0-manu-arxiv]: https://arxiv.org/abs/1603.05529
[qprop-2.0-manu]: https://www.sciencedirect.com/science/article/pii/S0010465516301801
