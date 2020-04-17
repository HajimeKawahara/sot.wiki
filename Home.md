In the near future, direct imaging missions will search for Earth-like planets around nearby stars. One of the problems is how to characterize the planet's surface. To address this question, we are developing a surface map and components reconstruction method using a one-dimensional light curve of a direct-imaged planet. The orbital motion and spin rotation of a planet convey information about the spherical surface to the time-series of the light curve. In the future, this theoretical work will be tested in the era of space direct imaging of exoplanets. This wiki was made to gather information on the methods, codes, literature, and so on, related to the time-series analysis of the reflected light curve of an exo-Earth for further development of this problem.

# Methods

## Spin-Orbit Tomography (SOT)

SOT solves d = W m

d: data vector (time), W: 2D geometric kernel (time x surface position), m: geography (surface position)

## Rotational Unmixing

[Rotational Unmixing](https://github.com/HajimeKawahara/sot/wiki/Rotational-Unmixing) solves 1D mapping+spectral unmixing.

D = bar{W} A X

D: data matrix (time x band), bar{W}: 1D geometric kernel (time x surface position), A: geography (surface position x component), X: spectral components (component x band)

Proposed by Cowan and Strait (2013).

## Spin-Orbit Unmixing (SOU)

SOU solves SOT+spectral unmixing D = W A X

D: data matrix (time x band), W: 2D geometric kernel (time x surface position), A: geography (surface position x component), X: spectral components (component x band)

## Frequency Modulation
<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/00_freq.png" width=250px>

# Datasets

## Satellites

- TESS
- EPOXI 
- DSCOVR

## Radiative Transfer Simulation


