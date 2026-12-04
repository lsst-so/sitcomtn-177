.. _validation:

Validation
==========

This technote does not show that using a covariance improves the active
optics loop.  That is the purpose of a separate validation study, which is
in progress.  This chapter gives what is needed to follow it: the matrices
that exist, a first test of each of them in the state estimator, and the
matrices recommended for the closed-loop tests.

.. note::

   The numbers of this chapter are first results of the validation study
   (December 2026).  They are computed in the notebooks of that study, not
   in those of this technote, and may be revised there.

The Matrices at a Glance
------------------------

.. list-table:: The covariance matrices discussed in this technote.
   :header-rows: 1
   :widths: 16 20 22 14 28

   * - Matrix
     - One sample
     - Removed before the covariance
     - Size
     - Data and file
   * - Measured, all visits
     - One visit of a corner sensor
     - Straight line per stability block
     - 84 × 84, four corners
     - 540 visits, 22 October -- 9 November 2025;
       ``onsky_stability_covariance_all.yaml``
   * - Measured, environment-clipped
     - Same
     - Same
     - Same
     - 357 of those visits (donut blur <= 1.25 arcsec, elevation 60
       degrees); ``onsky_stability_covariance_clipped.yaml``
   * - Simulated
     - One 15 s exposure of a corner sensor through simulated turbulence
     - Nothing: atmosphere only, no sensor, no wavefront estimation, no
       telescope
     - 76 × 76, four corners, Z4--Z22
     - Simulation of :cite:`2015ApOpt..54.9045X`; ``covM86.mat``
   * - FAM donut pairs
     - One donut pair at the field radius of the corner sensors
     - The part of its visit that the optics can produce, and the intrinsic
       wavefront
     - 21 × 21, one position
     - 24,199 donut pairs of 37 visits, 15--17 March 2026;
       ``intrinsic_cov_edge.parquet``
   * - FAM regions
     - One visit of a region of the field edge (median of 13 donut pairs)
     - Same as the FAM donut pairs
     - 84 × 84, four regions
     - 191 visits, 15--24 March 2026; ``fam_region_residuals.csv``
   * - FAM regions with the optical state left in
     - Same as the FAM regions
     - The intrinsic wavefront only
     - 84 × 84, four regions
     - 889 FAM images; ``wfs_mimic_cov84.parquet`` of the Measured
       Intrinsic Wavefront study, not in this repository

First Test: Noise of One State Estimate
---------------------------------------

The state estimator models the Zernikes of the four corner sensors as
:math:`\mathbf{y} = \mathbf{A}\mathbf{x} + \mathbf{n}`, with
:math:`\mathbf{A}` the sensitivity matrix, :math:`\mathbf{x}` the optical
state and :math:`\mathbf{n}` the noise.  Given a noise covariance
:math:`\mathbf{C}_n`, its estimate is

.. math::

   \hat{\mathbf{x}} = (\mathbf{A}^T \mathbf{C}_n^{-1} \mathbf{A})^{-1}
   \mathbf{A}^T \mathbf{C}_n^{-1}\, \mathbf{y}

With the identity for :math:`\mathbf{C}_n` this is the pseudo-inverse of
:math:`\mathbf{A}`, which is what the loop uses today.

The test passes the detrended Zernikes of the stability visits through the
estimator.  The optics were not being changed during those visits and the
slow drift is removed, so the input is taken as noise only, and whatever
comes out is noise put into the optical state.  That noise is expressed as
a wavefront error: the estimated state is turned back into Zernikes at the
31 field points ``ts_ofc`` uses to integrate image quality, the Zernikes are
added in quadrature at each point, and the RMS is taken over the field and
the visits.

- Estimator: ``ts_ofc`` v4.10.0 with the configuration ``MTAOS/v14`` of
  ``ts_config_mttcs``, both hexapods, M1M3 bending modes 1--7 and M2 bending
  modes 1--5, the 12 most sensitive combinations of them kept
  (``truncation_index`` 12), rotator angle 0, the 21 measured Zernikes.
- A matrix measured on the stability visits is never applied to the nights
  it was built from: for each night it is rebuilt from the other nights.
  The other matrices are applied as they are.
- Each ratio has a 95 % interval from resampling whole nights.

.. list-table:: Wavefront noise put into the optical state by one estimate
   (nm RMS over the field), and its ratio to no covariance with the 95 %
   interval.  In each column the measured matrix is built from the visits
   of that column, on the other nights.
   :header-rows: 1
   :widths: 40 30 30

   * - Covariance given to the estimator
     - 357 good-conditions visits
     - All 540 visits
   * - None (identity, as today)
     - 255 nm
     - 264 nm
   * - Measured, complete
     - 234 nm, 0.92 (0.88--0.96)
     - 225 nm, 0.85 (0.82--0.90)
   * - Measured, terms between corners set to zero
     - 207 nm, 0.81 (0.77--0.85)
     - 210 nm, 0.80 (0.77--0.83)
   * - Measured, variances only
     - 278 nm, 1.09 (1.06--1.11)
     - 286 nm, 1.09 (1.07--1.11)
   * - FAM donut pairs, same block at every corner
     - 225 nm, 0.88 (0.86--0.91)
     - 233 nm, 0.88 (0.86--0.91)
   * - FAM donut pairs, variances only
     - 268 nm, 1.05 (1.03--1.06)
     - 276 nm, 1.05 (1.04--1.06)
   * - FAM regions
     - 256 nm, 1.00 (0.98--1.04)
     - 263 nm, 1.00 (0.98--1.02)
   * - FAM regions, terms between regions set to zero
     - 235 nm, 0.92 (0.90--0.94)
     - 241 nm, 0.91 (0.90--0.93)
   * - FAM regions with the optical state left in
       (``wfs_mimic_cov84.parquet``)
     - 599 nm, 2.35 (2.15--2.58)
     - 623 nm, 2.36 (2.20--2.58)
   * - Simulated, on the 17 Zernikes it shares with the measured matrix
     - 1064 nm, 4.2 (3.8--4.7)
     - not computed

1. **A measured covariance lowers the noise of one estimate by 8 to 20 %.**
   The complete measured matrix gives 0.92 of the no-covariance noise with
   357 visits and 0.85 with 540; without its terms between corners it gives
   0.81 and 0.80.

2. **The gain is in the terms between the Zernikes of one sensor.**  With
   the variances alone the estimate is 9 % noisier than with no covariance.
   With the terms between corners set to zero it is better than with the
   complete matrix (0.81 against 0.92), on all 8 nights, and 357 visits then
   do as well as 540.  Halving the terms between corners instead gives
   0.82: no intermediate weight does better than zero.

3. **The terms between corners help only on the nights they were measured
   on.**  Applied to the nights it was built from, the complete matrix
   gives 162 nm and the one without the terms between corners 189 nm; on
   other nights the order is reversed (234 and 207 nm).  The part of the
   noise shared between corners is real (:ref:`matrix-contents`), but as
   measured here it does not carry over from one night to another.

4. **A matrix from other data gives a similar gain.**  The covariance of
   single FAM donut pairs, from other exposures, another epoch and another
   definition of the residual, gives 0.88, on 7 of the 8 nights (on all 10
   with all visits).  It has nothing between corners, and its variances
   alone give 1.05.

5. **The FAM regions matrix gives no gain.**  1.00 as it is, with either
   choice of region for each corner, and 0.92 with its terms between
   regions set to zero.  What the FAM regions share between positions is
   not what the corner sensors share in the stability visits.

6. **Two matrices make the estimate noisier.**  The FAM regions matrix with
   the optical state left in (2.4 times) and the simulated matrix (4.2
   times; 4.1 to 6.2 times over the 24 possible assignments of its blocks
   to corners).  Both say that most of what the sensors see is common to
   the field: the same Zernike correlates at 0.65 and 0.77 between two
   positions, against 0.28 in the measured matrix.

The test has limits.  It is the noise of a single estimate; the loop
applies a fraction of each estimate and averages over visits, so this is
not the closed-loop result.  The stability residuals include changes of the
optics that a straight line does not remove, so part of what is called noise
here is signal.  All visits are at a rotator angle near 0 and all but two
blocks at an elevation of 60 degrees.  The numbers of the first column
depend on the choice of the good-conditions visits as the test set; the
second column shows they change little with all visits.

Matrices Recommended for the Closed-Loop Tests
----------------------------------------------

Five runs are recommended for the closed-loop simulation, with the files of
the previous chapter:

.. list-table::
   :header-rows: 1
   :widths: 30 36 34

   * - Run
     - File
     - Why
   * - No covariance
     - identity (``default_noise_covariance.yaml``)
     - The reference: what the loop does today
   * - Measured, environment-clipped
     - ``onsky_stability_covariance_clipped.yaml``
     - The matrix of this technote as exported
   * - Measured, environment-clipped, nothing between corners
     - ``onsky_stability_covariance_clipped_within_corners.yaml``
     - The lowest noise in the first test
   * - FAM donut pairs
     - ``fam_donut_pairs_covariance_same_block.yaml``
     - Independent data and another definition of the noise
   * - FAM regions
     - ``fam_regions_covariance.yaml``
     - The FAM matrix that has terms between positions; no gain in the
       first test, to be confirmed in closed loop

The all-visits matrix (``onsky_stability_covariance_all.yaml``) can be added
as a sixth run; in the first test it differs from the clipped one by the
number of visits more than by the conditions.

Two matrices are not recommended: ``wfs_mimic_cov84.parquet`` and the
simulated ``covM86.mat``.  Neither describes the noise of the corner
sensors, and both make a single estimate two to six times noisier.

Z20, Z21, Z27 and Z28 are placeholders in every file.  They have to be
treated in the same way in every run (left out of ``zn_selected``, or kept
in all runs), or the runs are not comparable.

Questions Left to the Validation Study
--------------------------------------

1. **Closed loop.**  Does the loop converge faster, or hold a lower
   steady-state error, with a covariance than without, and with which of
   the matrices above?
2. **Terms between corners.**  Are they not transferable because there are
   too few visits to measure them, or because what the corners share
   changes from night to night?
3. **What counts as noise.**  The stability residual keeps the changes
   shared by the corners that the FAM residual removes as optical state
   (:ref:`matrix-contents`).  Which of the two should the estimator be
   given?
4. **Choice of visits.**  Does the environment-clipped matrix do better or
   worse than the one from all visits, and how many visits are needed?
5. **Range of validity.**  Does a covariance hold at other rotator angles
   and elevations, and with the current wavefront estimation pipeline?

The main notebook contains a first look at DOF state estimates for one
stability block.  It is shown in the appendix for reference; it is not a
validation, because the block is part of the data the measured covariance
was built from.
