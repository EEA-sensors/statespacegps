# Authors #

Simo Särkkä <simo.sarkka@aalto.fi> (joint work with Robert Piche)

# Overview #

This repository contains the Matlab codes to reproduce the results in the paper

* * S. Sarkka and R. Piche (2014). On convergence and accuracy of state-space approximations of squared exponential covariance functions. In Proceedings of MLSP.([PDF](http://becs.aalto.fi/~ssarkka/pub/ss_se_mlsp.pdf))*

The software is distributed under the GNU General Public Licence (version 2 or later); please refer to the file  Licence.txt, included with the software, for details.

# Instructions #

To generate Figure 1 in the paper [1], issue the following command at Matlab prompt:


```
#!matlab
   conv_test1
```

To generate Figures 2-3, issue the following command:

```
#!matlab
   gp_test1
```

You should find the generated *.eps files in the current directory.