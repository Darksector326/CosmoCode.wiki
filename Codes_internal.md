# Internal codes

This site gives an overview of the codes that we are working on and that are
developed in the weekly CosmoCode sessions.

## Cygrid

Data gridding is a common task in astronomy and many other science disciplines. It refers to the resampling of irregularly sampled data to a regular grid. Cygrid can be used to resample data to any collection of target coordinates, although its typical application involves FITS maps or data cubes. The FITS world coordinate system standard is supported.

The regridding algorithm itself is based on the convolution of the original samples with a kernel of arbitrary shape. We introduce a lookup table scheme that allows us to parallelize the gridding and combine it with the HEALPix tessellation of the sphere for fast neighbor searches. For n input data points, cygrids runtime scales between O(n) and O(nlog n) and analyze the performance gain that is achieved using multiple CPU cores.

We also compare the gridding speed with other techniques, such as nearest-neighbor, and linear and cubic spline interpolation and find that it significantly outperforms other third-party Python modules, such as the linear and cubic spline interpolation provided by SciPy.

The [paper](http://adsabs.harvard.edu/abs/2016A%26A...591A..12W) and the [code](http://github.com/bwinkel/cygrid) are publicly available.

An introduction, including examples, images, and different ways to set up cygrid are shown in these [notebooks](http://nbviewer.jupyter.org/github/bwinkel/cygrid/blob/master/notebooks/index.ipynb).

Lastly, cygrid is in the PyPI index and can simply be installed by using `pip install cygrid`. We recommend using gcc-6, but we try to allow a wide range of compatibilities.
