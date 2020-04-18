# Formulation

The Spectral Unmixing in pixel by pixel is expressed as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU4.PNG" width=300px>

Then, combining the SU with the SOT, we obtain the unified model,

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU5.PNG" width=300px>.

The cost function is give by

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU1.PNG" width=300px>

## Nonnegative Matrix Factorization + L2-Volume Regularization

- The cost function of SOU-NMF
<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU2.PNG" width=400px>

- L2 and Determinant-type VR
<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_SOU3.PNG" width=400px>

# Packages
- In [sot](https://github.com/HajimeKawahara/sot) package, sot/nmfmap provides the NMF with the volume regularization version of SOU. 