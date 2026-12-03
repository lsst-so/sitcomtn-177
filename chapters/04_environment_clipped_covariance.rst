Environment-Clipped Covariance Analysis
=======================================

This chapter investigates how covariance matrices built from subsets of data
(clipped by observing conditions) affect DOF state estimates.

Motivation
----------

The measurement noise covariance depends on observing conditions.  During
poor seeing, wavefront measurements have higher variance and different
correlation structure than during good seeing.  Building a covariance matrix
from a specific subset of conditions may better represent the expected noise
during similar future observations.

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

Twelve of the 14 blocks were taken at an elevation of 60 degrees; the
altitude window removes the other two (one at 45 and one at 68 degrees).
The aggregate variant therefore holds 357 visits on 8 nights, all at the
same elevation.

.. figure:: /_static/08_clipped_covariance_comparison.png
   :alt: Clipped covariance matrices by blur bin
   :width: 100%

   Side-by-side comparison of covariance matrices for each variant.
   Left column: unclipped reference.  Right column: clipped variant, with
   the number of visits used.  The structure is the same in every variant;
   the variances grow with the blur, and the variants with few visits are
   visibly noisier.

DOF State Comparison
--------------------

State estimates of the same 40 visits as in the previous chapter
(9 November 2025, sequences 144--183) are recomputed using each clipped
covariance variant and compared to the baseline (Cov=False) and to the
unclipped covariance.

.. figure:: /_static/09_dof_clipped_overlay.png
   :alt: DOF states with clipped covariances
   :width: 100%

   Corner-style overlay plot comparing DOF state distributions across
   covariance variants:

   - Cov=False (baseline)
   - Unclipped (all data)
   - Aggregate clipped (blur <= 1.25 arcsec)

Positive Semi-Definiteness Constraint
-------------------------------------

A valid noise covariance matrix must be positive semi-definite (PSD), and
it must be positive definite to be inverted by the estimator.  A sample
covariance of *N* visits has rank at most *N* - 1.  With 84 measured
coefficients (21 Zernikes × 4 corners), fewer than 85 visits give a singular
matrix whose smallest eigenvalues are zero to rounding and can come out
slightly negative.

This is what happens for the two high-blur bins: 1.25 < blur <= 1.5 with 76
visits (4 negative eigenvalues, the smallest -2e-16 µm²) and blur > 1.5 with
31 visits (27 negative eigenvalues).  The other variants, including
blur <= 1.0 with 157 visits, are positive definite.  The notebook reports
this status for each variant; it still runs the state estimation with all of
them, and the results of the two singular variants should not be relied on.

.. note::

   Being positive definite is necessary, not sufficient: with 157 to 540
   visits for 84 coefficients the matrices are usable but still noisy
   estimates, and fewer visits means a noisier matrix.

Conclusions
-----------

1. **The noise depends on conditions**: the variances grow with the donut
   blur, so a covariance built from good-seeing visits has lower variances
   than one built from all visits.

2. **Sample size matters**: bins with fewer visits than coefficients give
   singular matrices.  The aggregate clipped variant (blur <= 1.25 arcsec,
   357 visits) is positive definite.

3. **Clipped and unclipped covariances give similar DOF estimates** for the
   block examined: both distributions are narrower than with no covariance
   and close to each other.  This comparison uses visits that are in both
   matrices.

4. **Deliverable**: the aggregate clipped covariance
   (``onsky_stability_covariance_clipped.yaml``) is exported for closed-loop
   tests, together with the unclipped one.  It represents one elevation
   with the blur bounded.  A follow-up analysis outside this technote, with
   the covariance always built from other nights, found that the clipped
   matrix leaves slightly more noise in the state estimate than the
   unclipped one (about 6 %), and that a random subset of 357 visits does
   the same as the clipped set: with these data the number of visits limits
   the matrix more than the conditions do.  Which matrix to deploy is open
   until it is tested in the loop.
