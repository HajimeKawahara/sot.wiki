## Spectral Unmixing

Spectral unmixing (SU) is a traditional technique in remote sensing. The data consist of a time x band matrix, <img src="https://render.githubusercontent.com/render/math?math=D = D(t_i, \lambda_l)">. SU disentangles  <img src="https://render.githubusercontent.com/render/math?math=D = A X">, where <img src="https://render.githubusercontent.com/render/math?math=A = ( A_k(t_i) )"> is a time-series of the surface components,  <img src="https://render.githubusercontent.com/render/math?math=X = X_k(\lambda_l)"> is the spectrum of the components, and k is the index of each component. SU is basically a matrix factorization. For the reflected light of a directly-imaged exoplanet, the purity of the dominant component for each time is quite low. It makes the problem more difficult than the case of traditional remote sensing. 

[Cowan+2009](https://ui.adsabs.harvard.edu/abs/2009ApJ...700..915C/abstract) used a Principle Component Analysis (PCA) as the matrix factorization. Although PCA has a strong assumption between inferred spectra (i.e. orthogonality), it well works for disentanglement of the dominant components of Earth spectra,i.e. clouds: In general, PC1 captures the cloud distribution.  Nonnegative matrix factorization is another choice for matrix factorization ([Kawahara 2020](https://arxiv.org/abs/2004.03931)). 

## Rotational Unmixing
Rotational Unmixing disentangles spectral components and a 1D averaged distribution using spin rotation ([Cowan and Strait (2013)](https://ui.adsabs.harvard.edu/abs/2013ApJ...765L..17C/abstract)). It solves this equation for A and X, 

<img src="https://render.githubusercontent.com/render/math?math=D = \overline{W} A X">

where <img src="https://render.githubusercontent.com/render/math?math=D">: data matrix (time x band), <img src="https://render.githubusercontent.com/render/math?math=\overline{W}">: 1D geometric kernel (time x surface position), <img src="https://render.githubusercontent.com/render/math?math=A">: geography (surface position x component), <img src="https://render.githubusercontent.com/render/math?math=X">: spectral components (component x band). For the rotational unmixing, see also [Fujii+2017](https://ui.adsabs.harvard.edu/abs/2017AJ....154..189F/abstract) and [Lustig-Yaeger+2019](https://arxiv.org/abs/1901.05011).

## Spin-Orbit Unmixing

The unification of spectral unmixing and spin-orbit tomography is called spin-orbit unmixing ([Kawahara 2020](https://arxiv.org/abs/2004.03931)).

The Spectral Unmixing in pixel by pixel is expressed as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU4.PNG" width=300px>

Then, combining the SU with the SOT, we obtain the unified model,

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU5.PNG" width=300px>.

The cost function is expressed as 

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU1.PNG" width=300px>

where the first term corresponds to likelihood and the second one is the regularization term. The norm with ``F'' is [the Frobenius norm](https://en.wikipedia.org/wiki/Matrix_norm#Frobenius_norm).

### Nonnegative Matrix Factorization + L2-Volume Regularization

- SOU-NMF uses the nonnegative condition for A and X as
<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU2.PNG" width=380px>

This is an extension of [nonnegative matrix factorization (NMF)](https://en.wikipedia.org/wiki/Non-negative_matrix_factorization) to a weighted version (W). 

- L2 for geography and a determinant-type volume regularization (VR) for spectra with the nonnegative condition work well. 
<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU3.PNG" width=340px>

The VR term is a practical method to achieve the simplex volume minimization for spectra, which is often used in the field of the remote sensing. The concept of the volume minimization was proposed by [Craig (1994)](https://ui.adsabs.harvard.edu/abs/1994ITGRS..32..542C/abstract) in the remote sensing field.

# Packages

- RU: [samurai](https://github.com/jlustigy/samurai) Rotational Unmixing by [Lustig-Yaeger et al](https://arxiv.org/abs/1901.05011).
- SOU: In [sot](https://github.com/HajimeKawahara/sot) package, sot/nmfmap provides the NMF with the volume regularization version of SOU. 
