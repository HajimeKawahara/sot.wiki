# Spin-Orbit Tomography

## L2 regularization

## L1+Total Squared Regularization

L1+TSV was tested by [Aizawa, Kawahara, Fan (2020)](https://arxiv.org/abs/2004.03941). Their code, [Spare](https://github.com/2ndmk2/Spare), is written in Python.

## Bayesian framework

The Bayesian framework was proposed by [Ben Farr et al (2018)](https://arxiv.org/abs/1802.06805), Their code [exocartographer](https://github.com/bfarr/exocartographer), is written in Python.

## How the obliquity is inferred?
The SOT can infer the spin parameters of a planet (obliquity and orbital phase at equinox) by minimizing the cost function or maximizing a posterior. The mechanism of how the spin parameters are inferred was extensively investigated by [Joel Schwartz et al. (2015)](https://arxiv.org/abs/1511.05152). Their code for this purpose is [ReflectDirect](https://github.com/joelcolinschwartz/ReflectDirect). 