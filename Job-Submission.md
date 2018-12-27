# torque

Example command for requesting job with one node and 16 processes per node:
``` bash
$QPROP_HOME/src/util/job/submit/torque/submit-all.pbs -l nodes=1:ppn=16
```
The script `submit-all.pbs` run all calculation steps: imaginary propagation, real propagation, and tsurff evaulation at once. All the trailing arguments will be passed to the arguments of `qsub` submission command for tsurff.

The possible output may be as the following:
``` bash
[ LOG ] Given tsurff_submit_arg: -l nodes=1:ppn=16
[ O K ] [Thu Dec 27 15:00:01 KST 2018] Submitted $QPROP_HOME/src/util/job/submit/torque/imag-real.pbs with job id: 91131.iREMB-S-M
[ O K ] [Thu Dec 27 15:00:02 KST 2018] Submitted $QPROP_HOME/src/util/job/submit/torque/tsurff.pbs with job id: 91132.iREMB-S-M
```