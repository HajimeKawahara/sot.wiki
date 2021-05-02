# Spin-Orbit Tomography
Spin-Orbit Tomography (SOT) solves a 2D planetary surface of a directly-imaged exoplanet from a 1D reflection light curve. 

## Brief History

Surface inhomogeneity of a directly-imaged exoplanet can be explored with photometric monitoring of the
reflected light as proposed by [Ford et al. (2001)](https://www.nature.com/articles/35091009). Diurnal variation, due to the rotation of the planet, provides the spin rotation period and a one-dimensional distribution of the surface (e.g. [Palle et al. 2008](https://iopscience.iop.org/article/10.1086/528677); [Cowan et al. 2009](https://iopscience.iop.org/article/10.1088/0004-637X/700/2/915); [Oakley & Cash 2009](https://iopscience.iop.org/article/10.1088/0004-637X/700/2/1428); [Fujii et al. 2010](https://iopscience.iop.org/article/10.1088/0004-637X/715/2/866)). A full two-dimensional inversion technique called “spin-orbit tomography” (analogous to computer tomography), hereafter SOT, was proposed by [Kawahara & Fujii (2010)](https://iopscience.iop.org/article/10.1088/0004-637X/720/2/1333). They used [Bounded-Variable Least-Squares](https://en.wikipedia.org/wiki/Non-negative_least_squares) to regularize geography because the SOT is an ill-posed problem. So far, various regularization or extension of the SOT have been proposed as explained below with the links of publicly available packages.

The word of "Tomography" is because it uses the same technique as Computer Tomography (CT), and because at the time I was writing [Kawahara & Fujii (2010)](https://iopscience.iop.org/article/10.1088/0004-637X/720/2/1333), I was in a bicycle accident and had a CT scan. The word "tomography" means amputation, which may be a little off the mark now that I think about it.

## Point Estimate 

[The original SOT](https://ui.adsabs.harvard.edu/abs/2010ApJ...720.1333K/abstract) used the nonnegativity and the maximum value of the albedo as the constraints of geography. Effectively, it works as a regulator of geography. Another strategy is the minimization of the cost function. The cost function consists of the negative log-likelihood term + the regularization term,

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/01_Q.PNG" width=250px>,

where d is the data vector (time-series of the reflection light), W is the geometric kernel, m is the geography (2D albedo distribution etc), R(m) is the regularization term.

### L2 Regularization 

The L2 (Tikhonov) regularization is often used for the SOT (e.g. [Kawahara and Fujii 2011](https://iopscience.iop.org/article/10.1088/2041-8205/739/2/L62), [Fujii and Kawahara 2012](https://iopscience.iop.org/article/10.1088/0004-637X/755/2/101),[Fan et al. 2018](https://iopscience.iop.org/article/10.3847/2041-8213/ab3a49)). The R(m) term for the L2 regularization is given by

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/01_L2.PNG" width=150px>

where lambda is the regularization parameter.

- The analytic solution is given by

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/01_L2ana.PNG" width=250px>.

where W = U Lambda V^T is the Singular Value Decomposition of W. 

- [Scikit-learn Ridge](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html) can optimize the cost function with the L2 regularization (SOT-L2). An example is given in [sot/tutorial](https://github.com/HajimeKawahara/sot/tree/master/tutorial) (sotl2_sklearn_ridge.ipynb). 

- Automatic differentiation and optimizers in [Pytorch](https://pytorch.org/) can also optimize SOT-L2. An example is given in [sot/tutorial](https://github.com/HajimeKawahara/sot/tree/master/tutorial) (sotl2_pytorch.ipynb).

### Gaussian Process

Gaussian process (GP) can also be used as a regularization. The GP-based regularization was developed for a Bayesian SOT rather than a point estimate. So, see the next section "Bayesian framework" for the details. 

### L1+Total Squared Variation (L1+TSV)

L1+TSV was tested by [Aizawa, Kawahara, and Fan. (2020)](https://arxiv.org/abs/2004.03941). Their code, [Spare](https://github.com/2ndmk2/Spare), is written in Python. The regularization term of L1+TSV is 

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/00_tsv1.png" width=250px>

where

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/00_tsv2.png" width=250px>

if the i and j-th pixels are adjacent Aij = 1, otherwise 0.

### Learned Denoiser using a Deep Neural Net (DNN)

Recently, [Asensio Ramos and Pallé (2020)](https://arxiv.org/abs/2012.04460) proposed a DNN-based approach for the regularization. Their approach (or the Plug-and-Play prior; PnP prior) replaces one of the two steps in the proximal mapping to a DNN-based denoiser. 

<img src="https://render.githubusercontent.com/render/math?math={\bf r}^{(k)} = {\bf m}^{(k-1)} - \rho \frac{\partial}{\partial {\bf m}^{(k-1)}} ||W {\bf m}^{(k-1)} - {\bf d}||^2 ">

and

<img src="https://render.githubusercontent.com/render/math?math={\bf m}^{(k)} = F({\bf r}^{(k)})">

where
<img src="https://render.githubusercontent.com/render/math?math=F({\bf r}^{(k)})">
is the learned denoiser. They trained the DNN using sets of the mock planet surface, which were randomly generated. They showed that their approach well retrieved a cloudless (i.e. static) geography and also was able to estimate the mean and variability of clouds for cloudy time-varying geography. Their code [neural_exocartography](https://github.com/aasensio/neural_exocartography) is python-based and uses pytorch. 

### Other Point Estimates 

- [BVLS](https://en.wikipedia.org/wiki/Non-negative_least_squares)  by [Kawahara and Fujii (2010)](https://ui.adsabs.harvard.edu/abs/2010ApJ...720.1333K/abstract) 
- Occamian approach by [Berdyugina and Kuhn (2019)](https://iopscience.iop.org/article/10.3847/1538-3881/ab2df3)
- Maximum likelihood with a constraint on the power spectrum, a constraint on albedo to 0-1, optimized by AdamOptimizer in TensorFlow ([Luger et al. (2019)](https://arxiv.org/abs/1903.12182)). The code is available at [earthshine](https://github.com/rodluger/earthshine) and [Starry](https://github.com/rodluger/starry). 

## Bayesian Framework

### Gaussian Process
The Bayesian framework was proposed by [Farr et al (2018)](https://arxiv.org/abs/1802.06805), Their code [exocartographer](https://github.com/bfarr/exocartographer), is written in Python.  Using a Gaussian process, they modeled the covariance of the model prior, which forces the smoothness of the map. In their model, the posterior distribution is expressed as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/00_bayes.png" width=350px>

where g is the spin parameters, and theta_GP is the hyperparameters of the Gaussian process. The approach by Farr et al. enables us to use a Markov-Chain Monte Carlo (MCMC) to estimate the uncertainty of the nonlinear parameters (e.g. axial tilt, spatial correlation of the geography ) as well as geography. 

The approach by [Kawahara and Masuda (2020)](https://arxiv.org/abs/2007.13096) starts from the analytic expression of the posterior for the Bayesian linear inverse problem as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/eq1.png" width=350px>

where Sigma_d and Sigma_m are the covariance matrices of the data and model. Then, they obtain the analytic expression of the marginal likelihood 

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/eq2.png" width=300px>

Based on Bayes' Theorum with this equation, one can sample the nonlinear parameters g (spin parameters) and theta (GP parameters) using an MCMC without directly sampling of the geography. Then, one can evaluate the posterior of geography as

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/eq3.png" width=270px>

where the parameters with a dagger are MCMC samples and N_s is the number of the sampling.

## Time-Varying Mapping

A time-varying mapping was tested by [Rodrigo Luger et al](https://arxiv.org/abs/1903.12182) using a single band light curve of Earth by TESS. Their approach is to use time-varying coefficients of spherical harmonics modeled by an orthogonal polynomial basis. Their code is given in [earthshine](https://github.com/rodluger/earthshine).

The approach by [Kawahara and Masuda (2020)](https://arxiv.org/abs/2007.13096) is fully Bayesian modeling of the dynamic map using Gaussian processes both for spatial and temporal directions, as schematically shown by this figure. 

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/aaa_scheme_dymap.png" width=400px>

The dynamic map has a huge number of free parameters, therefore, some mathematical tricks including an isomorphic transformation, a matrix transformation (i.e. Woodbury matrix identity) are used to reduce computational complexity and to save the RAM. 

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/iso.png" width=600px>

The code is available in [sot/dymap](https://github.com/HajimeKawahara/sot/tree/master/dymap).

## How Is the Obliquity Inferred?
The SOT can infer the spin parameters of a planet (obliquity and orbital phase at equinox) by minimizing the cost function or maximizing a posterior. The mechanism of how the spin parameters are inferred was extensively investigated by [Joel Schwartz et al. (2015)](https://arxiv.org/abs/1511.05152). Their code for this purpose is [ReflectDirect](https://github.com/joelcolinschwartz/ReflectDirect). 

# Packages

- [exocartographer](https://github.com/bfarr/exocartographer) Bayesian framework of a 2D mapping and obliquity measurement by [Ben Farr et al](https://arxiv.org/abs/1802.06805).
- [Spare](https://github.com/2ndmk2/Spare) L1+TSV regularization by [Masataka Aizawa et al.(2020)](https://arxiv.org/abs/2004.03941).
- [ReflectDirect](https://github.com/joelcolinschwartz/ReflectDirect) Python suite for analysis of planet reflected light by [Joel Schwartz et al](https://arxiv.org/abs/1511.05152).
- [starry](https://github.com/rodluger/starry) Tools for mapping planets and stars by [Rodrigo Luger et al](https://arxiv.org/abs/1903.12182).
- [earthshine](https://github.com/rodluger/earthshine) Mapping Earth using TESS data by [Rodrigo Luger et al](https://arxiv.org/abs/1903.12182)
- [neural_exocartography](https://github.com/aasensio/neural_exocartography) DNN-based denoiser (PnP) for regularization by [Asensio Ramos and Pallé (2020)](https://arxiv.org/abs/2012.04460) 

- in [sot](https://github.com/HajimeKawahara/sot) packages, [sot/tutorial](https://github.com/HajimeKawahara/sot/tree/master/tutorial) contains jupyter notebooks for L2 and Bayesian SOT, and [sot/dymap](https://github.com/HajimeKawahara/sot/tree/master/dymap) provides the dynamic mapping (time-varying mapping). 

## References
Now gathering references. Temporarily, see Introduction in [this paper](https://arxiv.org/pdf/2004.03931.pdf).



