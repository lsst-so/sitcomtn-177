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
sensors, the wavefront estimation and the telescope.  What they imply for
the state estimate is part of the validation study.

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

The file ``intrinsic_cov_edge.parquet`` (provided by Aaron Roodman; in
``notebooks/``) holds this covariance for the i band with the rotator within
3 degrees of 0: 24,199 donut pairs, the same 21 Zernikes as the matrices of
this technote, in µm² in the OCS frame.  The file does not record the visits
or the version of the processing; the note describes FAM visits of March
2026 fitted with Danish.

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
     - FAM exposures, 24,199 donut pairs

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
sensor.  Noise that is independent from one donut to the next would
therefore be smaller in the corner-sensor matrix than in the FAM matrix.
For Z4--Z15 it is larger, so most of the visit-to-visit variation of a
corner sensor is common to its donuts.  The FAM matrix leaves out, by
construction, the part of such variation that the fit of each visit absorbs.
The two data sets also differ in epoch, in exposure mode and possibly in the
wavefront estimation (not recorded for the stability data), so the
differences cannot be assigned to one cause.

The FAM matrix describes one sensor position and says nothing about the
noise shared between corners.  The same study also computes a covariance
over visits of FAM donuts pooled at four corner positions (84 × 84), which
would allow comparing that part too; it was not available for this technote.
How either matrix performs in the state estimate is part of the validation
study.
