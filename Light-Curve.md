# Integrated Reflected Light Curve from an Exoplanet

## Pixel-based Expression
_This subsection is based on Appendix A of [this paper](https://arxiv.org/pdf/2004.03931.pdf)_

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/geo.PNG" width=500px>,

 The outward energy from a facet  dA to a direction with a solid angle dOmega (left panel) is expressed as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aeq1.PNG" width=200px>,

where L_up is the upward [radiance](https://en.wikipedia.org/wiki/Radiance), and vartheta_1 is a zenith angle between a direction and a normal vector. Let us assume that we observe flux from a planet at a distance of d using a telescope with an effective area A_tel, then light in a cone with
a solid angle dOmega = dA_tel/d2 contributes to the flux. Therefore, the flux from a facet dA on a plane to the telescope
area dA_tel can be written as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aeq2.PNG" width=350px>,

We obtain the total flux from a planet as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aeq3.PNG" width=300px>,

The [bidirectional reflectance distribution function](https://en.wikipedia.org/wiki/Bidirectional_reflectance_distribution_function) (BRDF) of the surface element s is defined by the ratio of the outward radiance to the inward [irradiance](https://en.wikipedia.org/wiki/Irradiance)

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aeq4.PNG" width=300px>,

where vartheta_0 and varphi_0 are the solar zenith angle and azimuth angle, respectively, and varphi_1 is the azimuth angle to an observer. For most surface types, one can assume that the BRDF solely depends on a relative azimuth angle varphi = varphi_1 − varphi_0
instead of each azimuth angle as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aeq5.PNG" width=300px>,

Then, the stellar [irradiance](https://en.wikipedia.org/wiki/Irradiance) is expressed as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aeq6.PNG" width=300px>,

where a is the star-planet distance, and L_star and f_star are the stellar luminosity and flux, respectively. The flux from a
planet is expressed as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aeq7.PNG" width=350px>,

where IV is the illuminated and visible region as shown in the right panel. Assuming an isotropic reflection Rs
(vartheta_0, vartheta_1, varphi) = m(theta, phi), we obtain [Fredholm integral of the first kind](https://en.wikipedia.org/wiki/Fredholm_integral_equation#Equation_of_the_first_kind)

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aeq8.PNG" width=250px>,

where W_g(t, theta, phi) is the geometric kernel for the Lambert approximation

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aeq9.PNG" width=350px>,

the subscript **g** specifies the spin parameters. The discretization of the above equations yields the linear inverse problem of the SOT. 

## Spherical Harmonics

...Under construction

See 
[Haggard and Cowan (2018)](https://ui.adsabs.harvard.edu/abs/2018MNRAS.478..371H/abstract)
and 
[Luger et al. (2021)](https://arxiv.org/abs/2103.06275) for the formalization using spherical harmonics.

## Tips

### Pixelization
[HEALPix](https://ui.adsabs.harvard.edu/abs/2005ApJ...622..759G/abstract) is one of the standard pixelizations of a sphere. 

### Earth Albedo Spectral Library

- [ECOSTRESS spectral library](https://speclib.jpl.nasa.gov/) 


## Packages 
- [ReflectDirect](https://github.com/joelcolinschwartz/ReflectDirect) Python suite for analysis of planet reflected light by [Joel Schwartz et al](https://arxiv.org/abs/1511.05152).

- [EARL](https://github.com/HalHaggard/EARL) Spherical harmonics decomposition of reflected light by [Hal Haggard et al](https://arxiv.org/abs/1802.02075).

- [starry](https://github.com/rodluger/starry) Tools for mapping planets and stars by [Rodrigo Luger et al](https://arxiv.org/abs/1903.12182).

- [starrynight](https://github.com/rodluger/starrynight)