In the near future, direct imaging missions will search for Earth-like planets around nearby stars. One of the problems is how to characterize the planet's surface. A one-dimensional light curve of a direct-imaged planet will be useful to address this question because the orbital motion and spin rotation of a planet convey information about the spherical surface to the time-series of the light curve. This wiki was made for providing information on the methods, codes, literature, and so on, related to the time-series analysis of the reflected light curve of an exo-Earth for further development to tackle this problem. There are many very good packages for the methods written by the researchers in this field. To compile the links of these packages is also the aim of this wiki. Some of the methods are also implemented in [sot](https://github.com/HajimeKawahara/sot) package written in Python 3. It is still under construction and sorry for the incompleteness. Any suggestions are welcome ([e-mail](http://secondearths.sakura.ne.jp/en/_images/ml.png)).  

## Methods

- [Spin-Orbit Tomography (Mapping)](https://github.com/HajimeKawahara/sot/wiki/Spin-Orbit-Tomography) infers geography of a directly-imaged planet from a 1D time-series of the reflected light. It solves the equation of 
<img src="https://render.githubusercontent.com/render/math?math={\bf d} = W {\bf m}">
, where 
<img src="https://render.githubusercontent.com/render/math?math={\bf d}">
: data vector (time), 
<img src="https://render.githubusercontent.com/render/math?math=W">
: 2D geometric kernel (time x surface position), 
<img src="https://render.githubusercontent.com/render/math?math={\bf m}">
: geography (surface position). The extension to time-varying geography is also the linear inverse problem ignoring the spin parameters etc. But, it requires some mathematical tricks to solve it.  

- [Spectral Unmixing](https://github.com/HajimeKawahara/sot/wiki/Spectral-Unmixing) (SU) infers spectral components of the planet surface. An instantaneous spectrum from an exoplanet is a mixture of spectra from various surface types. SU disentangles these independent components from the multiband light curve, in some algorithms, with a simultaneous solution of geography.  

- [Frequency Modulation](https://github.com/HajimeKawahara/sot/wiki/Frequency-Modulation) method provides information on the spin parameters via the modulation factor of the instantaneous frequency.

## Misc

- [Information on datasets](https://github.com/HajimeKawahara/sot/wiki/Dataset) of ``Earth as an exoplanet''.

- [Analytic expression and packages for the reflected light curve](https://github.com/HajimeKawahara/sot/wiki/Light-Curve) are summarized.






