## Spectral Unmixing

Spectral unmixing (SU) is a traditional technique in remote sensing. The data consist of a time x band matrix, D = D(t_i, lambda_l). SU disentangles D = A X, where A = ( A_k(t_i) ) is a time-series of the surface components, X = X_k(lambda_l) is the spectrum of the components, and k is the index of each component. SU is basically a matrix factorization. For the reflected light of a directly-imaged exoplanet, the purity of the dominant component for each time is quite low. It makes the problem more difficult than the case of the traditional remote sensing. 

[Cowan+2009](https://ui.adsabs.harvard.edu/abs/2009ApJ...700..915C/abstract) used a Principle Component Analysis (PCA) as the matrix factorization. Although PCA has a strong assumption between inferred spectra (i.e. orthogonality), it well works for disentanglement of the dominant components of Earth spectra,i.e. clouds: In general, PC1 captures the cloud distribution.  Nonnegative matrix factorization is another choice for matrix factorization ([Kawahara 2020](https://arxiv.org/abs/2004.03931)). 

## Rotational Unmixing
Rotational Unmixing disentangles spectral components and a 1D averaged distribution using spin rotation ([Cowan and Strait (2013)](https://ui.adsabs.harvard.edu/abs/2013ApJ...765L..17C/abstract)). It solves equation 

D = bar{W} A X

D: data matrix (time x band), bar{W}: 1D geometric kernel (time x surface position), A: geography (surface position x component), X: spectral components (component x band)

for A and X. For the rotational unmixing, see also [Fujii+2017](https://ui.adsabs.harvard.edu/abs/2017AJ....154..189F/abstract) and [Lustig-Yaeger+2019](https://arxiv.org/abs/1901.05011).

## Spin-Orbit Unmixing

The unification of spectral unmixing and spin-orbit tomography is called spin-orbit unmixing ([Kawahara 2020](https://arxiv.org/abs/2004.03931)).

The Spectral Unmixing in pixel by pixel is expressed as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU4.PNG" width=300px>

Then, combining the SU with the SOT, we obtain the unified model,

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU5.PNG" width=300px>.

The cost function is given by

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU1.PNG" width=300px>

### Nonnegative Matrix Factorization + L2-Volume Regularization

- The cost function of SOU-NMF
<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU2.PNG" width=400px>

- L2 and Determinant-type VR
<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU3.PNG" width=400px>

# Packages

- RU: [samurai](https://github.com/jlustigy/samurai) Rotational Unmixing by [Lustig-Yaeger et al](https://arxiv.org/abs/1901.05011).
- SOU: In [sot](https://github.com/HajimeKawahara/sot) package, sot/nmfmap provides the NMF with the volume regularization version of SOU. 
