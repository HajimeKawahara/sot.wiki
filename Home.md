In the near future, direct imaging missions will search for Earth-like planets around nearby stars. One of the problems is how to characterize the planet's surface. A one-dimensional light curve of a direct-imaged planet will be useful to address this question because the orbital motion and spin rotation of a planet convey information about the spherical surface to the time-series of the light curve. This wiki was made for providing information on the methods, codes, literature, and so on, related to the time-series analysis of the reflected light curve of an exo-Earth for further development to tackle this problem. There are many very good packages for the methods written by the researchers in this field. To compile the links of these packages is also the aim of this wiki. Some of the methods are also implemented in [sot](https://github.com/HajimeKawahara/sot) package written in Python 3. It is still under construction and sorry for the incompleteness. Any suggestions are welcome (e-mail [me](http://secondearths.sakura.ne.jp/en/_images/ml.png) if you have).  

# Methods

- [Spin-Orbit Tomography (Mapping)](https://github.com/HajimeKawahara/sot/wiki/Spin-Orbit-Tomography) solves d = W m

d: data vector (time), W: 2D geometric kernel (time x surface position), m: geography (surface position)

- [Spectral Unmixing](https://github.com/HajimeKawahara/sot/wiki/Spectral-Unmixing) estimates spectral components from multicolor light curves.

- [Rotational Unmixing](https://github.com/HajimeKawahara/sot/wiki/Rotational-Unmixing) solves 1D mapping+spectral unmixing.

D = bar{W} A X

D: data matrix (time x band), bar{W}: 1D geometric kernel (time x surface position), A: geography (surface position x component), X: spectral components (component x band)

- [Spin-Orbit Unmixing](https://github.com/HajimeKawahara/sot/wiki/Spin-Orbit-Unmixing) solves SOT+spectral unmixing D = W A X

D: data matrix (time x band), W: 2D geometric kernel (time x surface position), A: geography (surface position x component), X: spectral components (component x band)

- [Frequency Modulation](https://github.com/HajimeKawahara/sot/wiki/Frequency-Modulation) method provides information on the spin parameters via the modulation factor of the instantaneous frequency.


- [Analytic expression and packages for the reflected light curve]() are summarized.

# Datasets

- TESS
- EPOXI 
- DSCOVR




