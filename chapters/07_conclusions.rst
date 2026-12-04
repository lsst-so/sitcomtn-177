Conclusions
===========

Summary
-------

1. **A measured covariance exists.**  540 visits in 14 stability blocks
   (22 October -- 9 November 2025) give a positive-definite covariance of
   Z4--Z26 (without Z20 and Z21) at the four corner sensors.

2. **The noise has two parts.**  One is shared between sensors up to 3.4
   degrees apart; the other is local to each sensor and couples pairs of
   Zernikes.

3. **It differs from the simulated, atmosphere-only covariance.**  The
   measured noise is 2 to 9 times larger and much less shared between
   corners.

4. **It differs from the covariance of single full-array-mode donut
   pairs.**  Three couplings between Zernikes of the same azimuthal order
   are the same in both.  The corner-sensor noise per visit is up to 2.6
   times larger for Z4--Z15, and the correlations that involve Z11, Z14,
   Z22 and Z26 differ.  The same donuts pooled at four positions of the
   field edge share noise between positions in other Zernikes than the
   corner sensors do; that residual has the correctable part of each visit
   removed, so the two do not define noise the same way.

5. **Two matrices are provided.**  One from all visits and one restricted to
   donut blur <= 1.25 arcsec at an elevation of 60 degrees (357 visits).
   They are close to each other.  Narrower condition bins do not have enough
   visits.

6. **In a first test, a covariance lowers the noise of one state estimate,
   and the gain is in the terms between the Zernikes of one sensor.**  On
   nights other than those it was built from, the clipped matrix gives 0.92
   of the no-covariance noise, and 0.81 with its terms between corners set
   to zero.  The covariance of single FAM donut pairs, from other data,
   gives 0.88.  The variances alone make the estimate noisier.

7. **One matrix of the FAM study is not a noise covariance.**
   ``wfs_mimic_cov84.parquet`` keeps the optical state of each visit and
   makes the estimate 2.4 times noisier; the simulated matrix makes it 4
   to 6 times noisier.

8. **Five runs are recommended for the closed-loop tests** (see
   :ref:`validation`): no covariance, the clipped matrix, the clipped
   matrix without the terms between corners, the FAM donut pairs as the
   same block at every corner, and the FAM regions.

9. **Not covered.**  Whether to use a covariance in the loop, and which
   matrix, is left to the validation study.

Future Work
-----------

- **Validation**: the closed-loop tests and the questions listed in
  :ref:`validation`.

- **More stability data**: at other rotator angles and elevations, and with
  the current wavefront pipeline; more visits also allow narrower condition
  bins.

- **What counts as noise**: the stability residual keeps the visit-to-visit
  changes shared by the corners that the FAM residual removes as optical
  state.  Which of the two the state estimator should be given is to be
  settled in the validation.

- **Record the provenance**: Butler collection and pipeline version of the
  Zernikes, stored with the cache.

- **Extended Zernike range**: when Z20, Z21 and higher-order Zernike
  measurements (Z27+) are available, include them in the covariance.
