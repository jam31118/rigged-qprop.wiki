# torque

Example command for requesting job with one node and 16 processes per node:
``` bash
$QPROP_HOME/src/util/job/submit/torque/submit-all.pbs -l nodes=1:ppn=16
```
The script `submit-all.pbs` run all calculation steps: imaginary propagation, real propagation, and tsurff evaulation at once. All the trailing arguments will be passed to the arguments of `qsub` submission command for tsurff.