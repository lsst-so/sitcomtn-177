Introduction
============

This technote is part of the AOS Closed-Loop Optimization effort.
The parent task (RSO-99, *Covariance Estimation*) aims to provide a measured
noise covariance matrix that the Optical Feedback Control (OFC) system can
use to weight wavefront measurements during closed-loop operations.

The OFC system in `ts_ofc <https://github.com/lsst-ts/ts_ofc>`_ uses a
``StateEstimator`` to infer degrees of freedom (DOFs) -- hexapod positions
and mirror bending modes -- from wavefront Zernike coefficients measured by
the four corner wavefront sensors (R00, R04, R40, R44).  By default, the
estimator assumes uniform, uncorrelated measurement noise.  Providing an
explicit noise covariance matrix allows the estimator to weight each Zernike
and each corner sensor according to its measured noise, and to account for
noise that is shared between sensors or between Zernikes.

Scope
-----

This technote documents:

1. The construction of a noise covariance matrix from on-sky stability test
   data
2. What the matrix contains, and how it compares with a simulated,
   atmosphere-only covariance and with a covariance measured from
   full-array-mode donuts
3. Environment-clipped variants (filtered by seeing and elevation)
4. The YAML files and how ``ts_ofc`` reads them
5. A first test of the matrices in the state estimator, and the matrices
   recommended for the closed-loop tests

It does not evaluate whether using a covariance improves the closed loop.
That is the subject of a separate validation study; :ref:`validation` gives
its first results and its open questions.

The computations are in two companion notebooks:

- ``notebooks/covariance_estimation_analysis.ipynb``: data collection,
  detrending, covariance construction, environment clipping and YAML export.
  It was run at the summit and needs the summit Butler, ConsDB and EFD.
- ``notebooks/covariance_matrix_contents.ipynb``: reads the exported YAML
  files and makes the figures of :ref:`matrix-contents`.  It runs anywhere.
