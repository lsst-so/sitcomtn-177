Environment-Clipped Covariance
==============================

This chapter describes the covariance matrices built from subsets of the
visits, selected by observing conditions.

Motivation
----------

The measurement noise may depend on observing conditions.  A covariance
matrix built from a specific range of conditions could then better represent
the noise expected in similar future observations, at the cost of using
fewer visits.  This chapter builds such matrices; it does not measure how
the noise changes with conditions.

Clipping Criteria
-----------------

Environment-clipped covariance matrices are built using two filters on the
ConsDB values of each visit:

1. **Donut blur FWHM** (``donut_blur_fwhm``): bins at <= 1.0, 1.0--1.25,
   1.25--1.5 and > 1.5 arcsec
2. **Altitude window**: 55 < ``altitude`` < 65 degrees, applied to every bin

An "aggregate" clipped covariance uses all visits with donut blur
<= 1.25 arcsec inside the altitude window.

.. list-table:: Visits in each variant (of 540)
   :header-rows: 1

   * - Variant
     - Blur cut only
     - Blur and altitude
     - Positive definite
   * - Unclipped
     - 540
     - 540
     - yes
   * - blur <= 1.25 (aggregate)
     - 407
     - 357
     - yes
   * - blur <= 1.0
     - 186
     - 157
     - yes
   * - 1.0 < blur <= 1.25
     - 221
     - 200
     - yes
   * - 1.25 < blur <= 1.5
     - 102
     - 76
     - no
   * - blur > 1.5
     - 31
     - 31
     - no

The altitude window removes the two blocks that are not at an elevation of
60 degrees (one at 45 and one at 68 degrees).  The aggregate variant
therefore holds 357 visits on 8 nights, all at the same elevation.  Its
header lists the visits used.

.. figure:: /_static/08_clipped_covariance_comparison.png
   :alt: Clipped covariance matrices by blur bin
   :width: 100%

   Covariance matrices for each variant.  Left column: unclipped reference.
   Right column: clipped variant, with the number of visits used.  The
   structure is the same in every variant; the variants with few visits are
   visibly noisier.

The aggregate clipped matrix is close to the unclipped one: 3 % less noise
overall, the same mean correlation between corners (0.28) and the same
condition number (see :ref:`matrix-contents`).

Positive Definiteness
---------------------

The estimator inverts the covariance, so the matrix must be positive
definite.  A sample covariance of *N* visits has rank at most *N* - 1.  With
84 measured coefficients (21 Zernikes × 4 corners), fewer than 85 visits
give a singular matrix whose smallest eigenvalues are zero to rounding and
can come out slightly negative.

This is what happens for the two high-blur bins: 1.25 < blur <= 1.5 with 76
visits (4 negative eigenvalues, the smallest -2e-16 µm²) and blur > 1.5 with
31 visits (27 negative eigenvalues).  The other variants, including
blur <= 1.0 with 157 visits, are positive definite.

.. note::

   Being positive definite is necessary, not sufficient: with 157 to 540
   visits for 84 coefficients the matrices are usable but still noisy
   estimates, and fewer visits means a noisier matrix.  The convergence
   figure of the construction chapter shows the covariance still changing as
   blocks are added.

Summary
-------

1. Two matrices are exported: the unclipped one (540 visits) and the
   aggregate clipped one (blur <= 1.25 arcsec, altitude 55--65 degrees, 357
   visits).  Both are positive definite.

2. The per-bin variants are not exported.  The two high-blur bins have fewer
   visits than coefficients and are singular.

3. With the present data, the conditions that can be separated are limited:
   all visits are at a rotator angle near 0, and all but two blocks at an
   elevation of 60 degrees.

Which of the two exported matrices should be used is a question for the
validation study.
