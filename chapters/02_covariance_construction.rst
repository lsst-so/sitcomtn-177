Covariance Matrix Construction
==============================

This chapter describes the data collection, processing, and covariance matrix
construction pipeline.

Data Collection
---------------

LSSTCam corner wavefront sensor Zernike coefficients (Z4--Z26, four corners:
R00, R04, R40, R44) are read from the Butler (``zernikesOCS`` of the dataset
``aggregateZernikesAvg``, in µm), and the observing conditions of the same
visits from ConsDB.  The data are 14 stability blocks taken on 10 nights
between 22 October and 9 November 2025 (``observation_reason =
aos_stability_test``): about 39 consecutive exposures per block at one
pointing with the optics left alone.  The blocks contain 546 exposures, of
which 540 have Zernikes for the four corners and are used.  Z20 and Z21 are
not estimated by the wavefront pipeline and are zero in the tables.

All blocks were taken with the camera rotator within 0.5 degrees of 0.
Twelve are at an elevation of 60 degrees, one at 45 and one at 68 degrees.
Eight are in r, five in i and one in y.

The Zernikes were read in January 2026 from the summit Butler
(``makeDefaultButler("LSSTCam")``) and cached; the cache is what every later
step uses.  The collection and the version of the wavefront estimation
pipeline that produced them are not recorded in the cache.

.. figure:: /_static/01_stability_nights_overview.png
   :alt: Overview of stability test nights
   :width: 100%

   Overview of the stability test exposures from ConsDB: number of
   exposures per band and night, elevation (``altitude``) and camera rotator
   angle of each block, and DIMM seeing, donut blur, wind speed and AOS FWHM
   along the sequence of exposures.

.. figure:: /_static/02_seeing_aos_metrics.png
   :alt: Seeing and AOS metrics
   :width: 100%

   Day-separated seeing and AOS metrics (donut blur FWHM, DIMM seeing),
   color-coded by band.

Detrending
----------

Before computing the covariance, Zernike time series are detrended to remove
slow drifts (e.g., thermal evolution, tracking errors) that would inflate
variance estimates.  A straight line is fitted to each coefficient over each
stability block and subtracted (``detrend_block`` in the notebook).

.. figure:: /_static/03_detrending_comparison.png
   :alt: Detrending comparison
   :width: 100%

   Comparison of Zernike coefficients before (trended) and after (detrended)
   for a representative stability block.

Covariance Matrix Construction
------------------------------

The noise covariance matrix :math:`\mathbf{C}_n` characterizes the measurement
uncertainty of the wavefront Zernike coefficients.  It tells the state
estimator which Zernikes and corners are noisy (large diagonal entries) and
which are correlated (large off-diagonal entries), enabling appropriate
down-weighting during state estimation.

Given :math:`N` exposures of detrended Zernike measurements, the sample
covariance is estimated as:

.. math::

   \hat{\mathbf{C}}_n = \frac{1}{N-1}\sum_{k=1}^{N}
   (\mathbf{y}_k - \bar{\mathbf{y}})(\mathbf{y}_k - \bar{\mathbf{y}})^T

where :math:`\mathbf{y}_k` is the 92-element Zernike vector (23 Zernikes × 4
corners) for exposure :math:`k`, and :math:`\bar{\mathbf{y}}` is the sample
mean across all exposures.

The diagonal elements :math:`[\hat{\mathbf{C}}_n]_{ii}` represent the variance
of each Zernike coefficient at each corner.  The off-diagonal elements
:math:`[\hat{\mathbf{C}}_n]_{ij}` capture correlations between different
Zernikes or different corners — for example, common-mode atmospheric effects
that affect all corners similarly, or optical aberrations that couple
specific Zernike modes.

In the notebook, this is computed using ``np.cov(data, rowvar=False)`` on
the stacked detrended Zernike arrays from all stability nights, maximizing
the sample size for a robust estimate.

For a detailed mathematical description of how this covariance matrix is used
in the OFC state estimator, see `SOTN-001: OFC Control Loop Mathematical
Description <https://sotn-001.lsst.io>`_, Section 2.2.

.. figure:: /_static/04_cumulative_covariance.png
   :alt: Cumulative covariance tracking
   :width: 100%

   Convergence of the covariance as stability blocks are added: norm of the
   difference between the covariance of the first *n* blocks and the
   covariance of all 14, for the detrended and the trended (raw) Zernikes.
   The detrended covariance approaches its final value steadily; the trended
   one is dominated by block-to-block offsets.

Remapping to the OFC Target Grid
--------------------------------

The measured covariance (Z4--Z26, 23 modes) is remapped to the OFC target
range (Z4--Z28, 25 modes).  Missing modes (Z27, Z28) and zero-valued modes
(Z20, Z21, which are not measured by the wavefront sensors) are assigned
diagonal variance = 1 µm² and off-diagonal covariance = 0.  This keeps the
matrix invertible.  A variance of 1 µm² is about 20 to 10⁴ times the measured
variances, so these terms carry almost no weight if they are selected in the
estimator; they are placeholders, not measurements.

Corner Order
------------

The ``StateEstimator`` applies the covariance block by block, in the order
of the sensors it is given: the *i*-th block of the matrix is used for the
*i*-th sensor.  The matrix therefore has to follow the order in which the
corner sensors reach the estimator.

The matrices are built in the order [R00, R04, R40, R44].  This is the order
of the corner sensors in the OFC configuration (``sample_points`` and
``sensor_ids_to_names`` in ``ts_config_mttcs``; increasing detector number
191, 195, 199, 203) and the order in which the notebook passes them to the
estimator.  It is called the canonical order in this technote and in the
headers of the YAML files.

.. figure:: /_static/05_covariance_matrix_canonical.png
   :alt: Remapped covariance matrix
   :width: 100%

   The final covariance matrix ``C_new`` in the canonical corner order
   [R00, R04, R40, R44].  The 4x4 block structure (one block per pair of
   corners) is visible, with each block containing 25x25 Zernike
   covariances.

YAML Export Format
------------------

The covariance matrix is exported to YAML for use by ``ts_ofc`` and
``ts_mtaos``.  The format matches the existing
``default_noise_covariance.yaml`` in ``ts_config_mttcs``.

The YAML header documents:

- Matrix dimensions and Zernike range
- Corner ordering
- Row index mapping (which rows correspond to which corner/Zernike)
- Data provenance (nights, sequence ranges, clipping criteria)
- Number of data points used

Example header::

   ---
    # Measurement noise covariance matrix (environment-clipped).
    # Clipping: donut_blur_fwhm <= 1.25 and 55 < altitude < 65
    # data_points = 357 (number of data points used to build this matrix)
    # Dimensions: (25*4,25*4) = (100,100). From j_min = 4 to j_max = 28.
    # Corner order: ['R00', 'R04', 'R40', 'R44'] (canonical ts_ofc)
    #
    # Each row is a YAML array '- [...]' representing one row of the
    # covariance matrix. The indexing is blocked by corner, with
    # 25 Zernikes (Z4-Z28) per corner:
    #
    #   Row indices  |  Meaning
    #   -------------|-------------------
    #   0-24          |  Z4-Z28 at corner R00
    #   25-49         |  Z4-Z28 at corner R04
    #   50-74         |  Z4-Z28 at corner R40
    #   75-99         |  Z4-Z28 at corner R44
    #
    # Night -> Sequence ranges (after clipping):
    # 20251022 : 206-244
    # 20251023 : 156-171, 174-180, 182-184, 186, 188, 192-193, 242-260, 262-280
    # ...

Each subsequent line is a YAML array ``- [v0, v1, ..., v99]`` representing
one row of the 100x100 covariance matrix.
