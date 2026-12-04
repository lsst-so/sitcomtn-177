.. _matrix-contents:

What the Covariance Matrix Contains
===================================

This chapter describes the measured matrix through three quantities, and
compares them with a simulated covariance and with a covariance measured
from full-array-mode donuts.  The figures are made by
``notebooks/covariance_matrix_contents.ipynb`` from the exported YAML files.
Unless stated otherwise they show the matrix built from all 540 visits; the
environment-clipped matrix (next chapter) is close to it in all three.

The matrix covers 21 Zernikes per corner (Z4--Z19 and Z22--Z26), 84
coefficients in total.  Its smallest eigenvalue is 7.5e-6 µm² and its
condition number is 1.4e4.

Noise of Each Zernike
---------------------

The square root of the diagonal is the RMS of each detrended coefficient
over the visits.

.. figure:: /_static/C01_noise_rms_per_corner.png
   :alt: Noise RMS per Zernike and corner
   :width: 100%

   Visit-to-visit noise of each Zernike at each corner sensor, from the
   all-visits matrix.  Dashed line: the environment-clipped matrix, mean of
   the four corners.

Astigmatism is the noisiest term: 170--210 nm RMS per corner for Z5 and Z6.
Z4, Z7--Z10 and Z14 are between 75 and 135 nm, spherical aberration (Z11) is
about 50 nm, and every other term is at or below 50 nm.  The four corners are
alike; the largest differences between them are in coma (Z7, Z8).  The
clipped matrix has 3 % less noise overall.

Because these are residuals after removing a straight line per block, they
include any real change of the optics that is not linear over a block, in
addition to the measurement noise.

The Same Zernike at Two Corners
-------------------------------

The off-diagonal blocks hold the covariance between corner sensors.  Four
pairs of corners are neighbours along a side of the focal plane (2.4 degrees
apart) and two are across the diagonal (3.4 degrees).

.. figure:: /_static/C02_same_zernike_between_corners.png
   :alt: Correlation of the same Zernike between corner sensors
   :width: 100%

   Correlation coefficient of the same Zernike between two corner sensors,
   for the six pairs of corners.

Part of the noise is common to sensors on opposite sides of the field.  The
correlation, averaged over the six pairs, is 0.41--0.54 for Z4, Z6, Z9, Z10,
Z15, Z18, Z19 and Z25, and below 0.15 for Z7, Z8, Z11, Z14, Z16, Z17, Z22
and Z26.  It changes little with separation: averaged over the Zernikes it
is 0.29 for the pairs 2.4 degrees apart and 0.26 for the pairs 3.4 degrees
apart.

Different Zernikes at the Same Corner
-------------------------------------

The diagonal blocks hold the covariance between the Zernikes of one sensor.

.. figure:: /_static/C03_within_corner_correlation.png
   :alt: Correlation between Zernikes of one corner sensor
   :width: 80%

   Correlation matrix between the Zernikes of one corner sensor, averaged
   over the four corners.  Values with \|r\| >= 0.7 are written in the lower
   triangle.

Nine pairs of Zernikes have \|r\| >= 0.7.  Six link terms of the same
azimuthal order and different radial order (Z6--Z12, Z7--Z17, Z8--Z16,
Z12--Z24, Z11--Z22, Z14--Z26), and three link spherical aberration with the
fourfold terms (Z11--Z14, Z11--Z26, Z22--Z26).  These are mostly the terms
with little correlation between corners.

A covariance that keeps only the variance of each coefficient describes
neither the part shared between corners nor these couplings.

Comparison with the Simulated Covariance
----------------------------------------

Before on-sky data existed, the only noise covariance for the corner sensors
was a simulation.  The file ``covM86.mat`` (provided by Bo Xin; in ``notebooks/``) holds the
covariance of Z4--Z22 at the four corner sensors (76 × 76, in nm², simulated
at 770 nm), as described in Section 4.D of :cite:`2015ApOpt..54.9045X`: 15 s
exposures through simulated Kolmogorov turbulence.  It contains the
atmosphere only: no sensor noise, no error of the wavefront estimation and no
telescope.

The simulated file does not record which of its four blocks is which
corner.  The integrated model of the same author
(`bxin/IM <https://github.com/bxin/IM>`_) loads this matrix and applies it to
its four corner field points in the order [R44, R04, R00, R40], which is
therefore the most likely order.  The main notebook assumed
[R00, R40, R04, R44] when it rearranged the blocks to the canonical order for
the figure below.

The assignment matters little, because the simulated matrix is nearly the
same for every corner: its four diagonal blocks differ from their mean by
8 to 16 %, and the correlation of the same Zernike between two blocks,
averaged over the Zernikes, is 0.75 to 0.79 for all six pairs.  The
quantities compared below are averages over corners and over pairs of
corners, which do not depend on the assignment at all.

.. figure:: /_static/06_sim_vs_meas_covariance.png
   :alt: Simulated vs measured covariance
   :width: 100%

   Simulated (left) and measured (right) covariance matrices on the same
   color scale, both remapped to Z4--Z28 in the canonical corner order.  The
   dark squares at the end of each block are the placeholders for terms a
   matrix does not have (Z23--Z28 for the simulated one).

.. figure:: /_static/C04_measured_vs_simulated_noise.png
   :alt: Measured and simulated noise per Zernike
   :width: 100%

   Noise RMS per corner in the measured and the simulated matrix, for the 17
   Zernikes both have, and their ratio.

.. figure:: /_static/C05_measured_vs_simulated_between_corners.png
   :alt: Measured and simulated correlation between corners
   :width: 100%

   Correlation of the same Zernike between two corner sensors in the
   measured and the simulated matrix.

The two matrices differ in three ways:

1. **Size of the noise.**  The measured noise is about twice the simulated
   one for Z4--Z6, Z9, Z10, Z18 and Z19, 2.5 to 4.2 times for Z7, Z8 and
   Z12--Z17, 5 times for Z22 and 9 times for Z11.  With the 17 Zernikes
   added in quadrature: 373 nm per corner measured, 166 nm simulated.

2. **Sharing between corners.**  In the simulation the same Zernike
   correlates at 0.62--0.87 between two corners, for every Zernike (mean
   0.77).  On sky the mean is 0.29, from 0.01 for Z11 to 0.54 for Z4 and Z9.
   The simulated noise is mostly common to the four sensors; most of the
   measured noise is local to each sensor.

3. **Conditioning.**  The simulated matrix has a condition number of 1.2e6,
   against 1.1e4 for the measured one on the same Zernikes.

These differences are expected in kind, since the simulation leaves out the
sensors, the wavefront estimation and the telescope.  What they do in the
state estimate is shown in :ref:`validation`.

Comparison with a Covariance from Full-Array-Mode Donuts
--------------------------------------------------------

A second measured covariance comes from the Measured Intrinsic Wavefront
study of Aaron Roodman
(`note <https://github.com/aaronroodman/rubin-work/blob/main/notes/aos-measured-intrinsics/note.md>`_).
It is built from full-array-mode (FAM) exposures, in which the whole focal
plane is out of focus:

- each intra/extra-focal pair of donuts on one CCD is fitted to give one set
  of Zernikes;
- for every visit, the part of the wavefront that the optical degrees of
  freedom can produce (50 degrees of freedom, 34 modes) is fitted over the
  field and removed;
- the median over the visits of what is left is the intrinsic wavefront;
- the covariance is that of the single donut pairs about the intrinsic
  wavefront, for the pairs at the field radius of the corner sensors
  (1.52--1.75 degrees).

In more detail, each Zernike of the pupil is fitted over the field of a
visit with the first six Zernike polynomials of the field position
(a constant, two tilts, a defocus and two astigmatisms, on a disk of radius
1.8 degrees).  The fitted coefficients are projected onto what 34
combinations of the 50 optical degrees of freedom can produce, and that
part is evaluated at the position of each donut pair and subtracted.  The
intrinsic wavefront is the median of the remainder over the visits, on a
grid of 73 × 73 cells covering ±1.8 degrees; the fit and the median are
iterated three times, starting from the optical model.  The residual of
donut pair :math:`d` of visit :math:`v`, at field position
:math:`\boldsymbol{\theta}_d`, is

.. math::

   \mathbf{r}_d = \mathbf{z}_d - \mathbf{c}_v(\boldsymbol{\theta}_d)
   - \mathbf{w}(\boldsymbol{\theta}_d)

where :math:`\mathbf{z}_d` are the measured Zernikes of the pair,
:math:`\mathbf{c}_v` is the part of visit :math:`v` that the optics can
produce and :math:`\mathbf{w}` is the intrinsic wavefront, interpolated
linearly on its grid.  The covariance is that of :math:`\mathbf{r}_d` over
the donut pairs.

The file ``intrinsic_cov_edge.parquet`` (provided by Aaron Roodman; in
``notebooks/``) holds this covariance for the i band with the rotator within
3 degrees of 0: 24,199 donut pairs, the same 21 Zernikes as the matrices of
this technote, in µm² in the OCS frame.  It is the output of the build
``d12-A_50_34_i`` of that study for this rotator bin: 37 visits of 15--17
March 2026 (programme BLOCK-T614 triplets, elevation 65--75 degrees), fitted
with Danish 1.2.0 (``ts_wep`` 17.6.1).

The two covariances are different in kind:

.. list-table::
   :header-rows: 1
   :widths: 22 39 39

   * -
     - This technote
     - FAM donuts
   * - One sample
     - One visit at one corner sensor (average of the donuts of the sensor)
     - One donut pair
   * - Reference removed
     - Straight line per stability block
     - Fit of the optical state of each visit, and the intrinsic wavefront
   * - Size
     - 84 × 84: four corners
     - 21 × 21: one sensor position, nothing between corners
   * - Data
     - Corner sensors, 540 visits, October--November 2025
     - FAM exposures, 37 visits, 24,199 donut pairs, March 2026

The FAM matrix is therefore compared with the diagonal blocks of the
all-visits matrix (the Zernikes of one corner sensor).  For the noise, the
figure also shows the part of the corner-sensor variance that is not shared
with the other corners: the variance of a Zernike at a corner minus its mean
covariance with the same Zernike at the other three corners.

.. figure:: /_static/C06_sensor_vs_fam_donut_noise.png
   :alt: Noise per Zernike in the corner sensors and in single FAM donut pairs
   :width: 100%

   Noise RMS of each Zernike for one visit of a corner sensor (this
   technote, all visits) and for a single FAM donut pair, and their ratio.
   Open symbols: the corner-sensor noise without the part shared with the
   other corners.

.. figure:: /_static/C07_sensor_vs_fam_donut_correlation.png
   :alt: Correlation between Zernikes in the corner sensors and in single FAM donut pairs
   :width: 100%

   Correlation between the Zernikes of one sensor: corner sensors per visit,
   mean of the four corners (left), and FAM donut pairs (right).

1. **Size of the noise.**  With the 21 Zernikes added in quadrature, the
   noise is 375 nm for one visit of a corner sensor and 237 nm for one FAM
   donut pair.  The corner-sensor noise is the larger one for Z4--Z15: 2.6
   times for Z4 and Z14, about 2 times for Z5, Z6 and Z11, 1.6--1.7 times
   for Z12 and Z13, and 1.1--1.4 times for Z7--Z10 and Z15.  The two are
   within 25 % for Z16--Z19 and Z23--Z26.  Z22 goes the other way: 10 nm in
   the corner sensors, 36 nm in the FAM donut pairs.

2. **Without the part shared between corners.**  The corner-sensor noise
   drops to 307 nm.  It then equals the FAM value within 12 % for Z7--Z10
   and Z15.  It stays 1.4--1.7 times larger for Z4--Z6, and 2.0 and 2.5
   times larger for Z11 and Z14, which are not shared between corners.

3. **Correlations between Zernikes.**  The couplings Z6--Z12, Z7--Z17 and
   Z8--Z16 are the same in both (table below), and so are the weaker
   Z5--Z13 and Z10--Z18 (-0.5 to -0.6 in both).  The pairs that involve
   spherical aberration (Z11, Z22) and the fourfold terms (Z14, Z26) are
   not: two are much weaker in the FAM donut pairs and two have the opposite
   sign.  These are the Zernikes whose noise differs most.  Over all 210
   pairs of Zernikes, the two sets of correlation coefficients correlate at
   0.41.

4. **Conditioning.**  The FAM matrix has a condition number of 2.1e2; the
   four corner blocks of the all-visits matrix have 2.3e3 to 3.1e3.

.. list-table:: Correlation between two Zernikes of one sensor, for the nine
   pairs with \|r\| >= 0.7 in the corner sensors.
   :header-rows: 1
   :widths: 30 35 35

   * - Pair
     - Corner sensors, per visit
     - FAM donut pairs
   * - Z6--Z12
     - -0.78
     - -0.72
   * - Z7--Z17
     - -0.84
     - -0.83
   * - Z8--Z16
     - -0.86
     - -0.82
   * - Z11--Z26
     - +0.83
     - +0.65
   * - Z12--Z24
     - -0.75
     - -0.45
   * - Z11--Z14
     - -0.81
     - -0.26
   * - Z14--Z26
     - -0.90
     - -0.20
   * - Z11--Z22
     - -0.82
     - +0.56
   * - Z22--Z26
     - -0.74
     - +0.76

A per-visit value of a corner sensor is an average over the donuts of that
sensor (the number of donuts per sensor is not in the Zernike table).  Noise that is independent from one donut to the next would
therefore be smaller in the corner-sensor matrix than in the FAM matrix.
For Z4--Z15 it is larger, so most of the visit-to-visit variation of a
corner sensor is common to its donuts.  The FAM matrix leaves out, by
construction, the part of such variation that the fit of each visit absorbs.
The two data sets also differ in epoch, in exposure mode and possibly in the
wavefront estimation (not recorded for the stability data), so the
differences cannot be assigned to one cause.

FAM Donuts at Four Positions of the Field Edge
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The FAM matrix above describes one position.  To look at the noise shared
between positions, the same per-donut residual was rebuilt from the products
of the build and reduced, for each visit, to its median over the donut pairs
in four regions of the field edge 90 degrees apart: one vector of Zernikes
per region and visit, as the four corner sensors give.  The corner sensors
are on the diagonals of the focal plane, where FAM has no donuts, so the
regions are on the field axes, at field radius 1.60--1.725 degrees and 7.5
degrees wide in azimuth (the regions of the ``wfs_mimic`` step of the same
study).  Neighbouring regions are 2.4 degrees apart and opposite ones 3.3
degrees, against 2.4 and 3.4 degrees for the corner sensors.

.. figure:: /_static/C08_corner_sensors_and_fam_regions.png
   :alt: Positions of the corner sensors and of the FAM regions in the field
   :width: 60%

   The corner wavefront sensors and the four FAM regions in the field.  The
   regions are named by their azimuth from the +x field axis.

The table ``notebooks/fam_region_residuals.csv`` holds these medians for the
five rotator angles of the build taken in March 2026: 191 visits on four
nights (15, 16, 17 and 24 March), with 13 donut pairs per region on median
(3 to 21; a visit is used when each region has at least 3).
The rebuilt residual reproduces ``intrinsic_cov_edge.parquet`` to rounding
in each of the five rotator bins.

.. figure:: /_static/C09_sensor_vs_fam_region_between_positions.png
   :alt: Correlation of the same Zernike between two positions, corner sensors and FAM regions
   :width: 100%

   Correlation of the same Zernike between two positions over the visits:
   the corner sensors (this technote, all visits) and the FAM regions.
   Top: neighbours, 2.4 degrees apart.  Bottom: across the field.

1. **Size of the noise.**  One visit of a FAM region has 157 nm of noise
   (21 Zernikes in quadrature), against 375 nm for one visit of a corner
   sensor and 237 nm for a single FAM donut pair.  The corner sensors are
   2 to 4 times noisier than the FAM regions for Z4--Z15; the two agree
   within about 20 % for Z16--Z19 and Z23--Z25.  The median of 13 donut
   pairs is at most 2 times less noisy than a single pair, where noise
   independent between pairs would give about 2.9: most of the residual of a
   donut pair is shared with the other pairs of its region.

2. **Sharing between positions.**  Both data sets share noise between
   positions, in different Zernikes.  The corner sensors share Z4--Z6, Z9,
   Z10, Z12, Z13, Z15, Z18, Z19 and Z25 (0.3 to 0.55).  The FAM regions
   share Z4 (0.57 and 0.72), Z11 (0.59 and 0.47), Z22 (0.99) and Z23--Z26
   (0.2 to 0.75).  For Z5, Z7--Z10 and Z15--Z19 the FAM regions share
   nothing or are anti-correlated (-0.33 and -0.41 across the field for Z9
   and Z10).  Averaged over the Zernikes: 0.29 and 0.26 for the corner
   sensors, 0.18 and 0.12 for the FAM regions.

3. **Night-to-night changes.**  Part of what the FAM regions share changes
   from night to night: the Z22 residual, averaged over the four regions,
   is -56, +38, +3 and +7 nm on the four nights.

The two data sets do not define noise the same way.  In the stability
blocks, noise is everything that changes from one visit to the next around a
straight line.  In the FAM residual, the part of each visit that the optics
could produce is fitted and removed first.  A change that is common to the
field and that the optics could produce is therefore noise in the first and
optical state in the second, which is consistent with the corner sensors
having more noise in Z4--Z15 and sharing Z5, Z6, Z9, Z10 and Z15 between
corners while the FAM regions do not.  Neither data set tells whether that
shared part is the atmosphere of one exposure or a change of the optics.
Which definition the state estimator should be given is a question for the
validation study; a first test of each matrix in the estimator is in
:ref:`validation`.

A Matrix of the Same Study That Is Not a Noise Covariance
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The same study has an 84 × 84 matrix of its own for these four regions,
``wfs_mimic_cov84.parquet``, written by its ``wfs_mimic`` step from 889 FAM
images at five rotator angles.  It mimics four wavefront sensors at the
field edge, and it uses a different deviation: the median Zernikes of each
region minus the intrinsic wavefront, **without** removing the part of each
visit that the optics can produce.  It therefore contains the optical state of each visit in addition
to the noise:

- 765 nm per region (21 Zernikes in quadrature), against 157 nm for the
  residual of the previous section;
- 499 nm in focus (Z4) alone, correlated at 0.95 between regions;
- a mean correlation of the same Zernike between two regions of 0.65,
  against 0.16 for the residual of the previous section.

A state estimator given this matrix is told that most of what the sensors
see is noise common to the field, when it is the state the estimator is
there to measure.  It is not a noise covariance and should not be used as
one; in the first test of :ref:`validation` it makes the state estimate 2.4
times noisier than no covariance at all.  The matrix compared in this
chapter is the one of the previous section, built here from the residual
that has the optical state removed.  ``wfs_mimic_cov84.parquet`` is not in
the repository of this technote.
