State Estimation Comparison
===========================

This chapter compares DOF state estimates under different noise covariance
assumptions.

Overview
--------

The ``StateEstimator.dof_state()`` method in ``ts_ofc`` estimates the
optical system state (hexapod positions, mirror bending modes) from
wavefront Zernike measurements.  The noise covariance matrix determines
how measurements are weighted in the least-squares estimation.

Three covariance configurations are compared:

- **Cov=False**: No noise covariance (uniform weighting, equivalent to
  ordinary least squares)
- **SimCov**: A simulated, atmosphere-only covariance matrix
- **MeasuredCov**: The newly measured covariance from on-sky stability data
  (all 540 visits)

Simulated Covariance Matrix
---------------------------

The simulated covariance matrix (SimCov) is the file ``covM86.mat`` provided
by Bo Xin.  It holds the covariance of Z4--Z22 at the four corner sensors
(76 × 76, in nm², simulated at 770 nm), as described in Section 4.D of
:cite:`2015ApOpt..54.9045X`: 15 s exposures through simulated Kolmogorov
turbulence.  It contains the atmosphere only: no sensor noise, no error of
the wavefront estimation and no telescope.

The file does not record which of its four blocks is which corner.  The
notebook assumes the order [R00, R40, R04, R44] and permutes it to the
``ts_ofc`` order.  For the comparison the matrix is converted to µm² and
remapped to Z4--Z28 in the same way as the measured one; here the
placeholders (variance 1 µm², no covariance) are Z23--Z28.

Simulated vs Measured Covariance
--------------------------------

Before comparing state estimates, we examine the covariance matrices
themselves.

.. figure:: /_static/06_sim_vs_meas_covariance.png
   :alt: Simulated vs measured covariance
   :width: 100%

   Side-by-side comparison of simulated and measured covariance matrices,
   on the same color scale.  In the simulated matrix (left) the four
   diagonal blocks and the twelve off-diagonal blocks look alike: the noise
   of a Zernike is almost as strong between two corners as within one.  In
   the measured matrix (right) the diagonal blocks are much stronger than
   the off-diagonal ones: most of the noise is local to each sensor, and
   the within-sensor covariances between different Zernikes are larger.
   The dark squares at the end of each block are the placeholders.

The two matrices are therefore not alike.  The measured variances are larger
(for example 39, 87 and 105 nm RMS simulated for Z4, Z5 and Z6, against
roughly 80, 180 and 200 nm measured), and the correlation of the same Zernike
between two corners is strong in the simulation and weak to moderate on sky
(see also the correlation matrices in the appendix).

DOF State Distributions
-----------------------

State estimates are computed for the 40 visits of one stability block
(9 November 2025, sequences 144--183) under each covariance configuration,
for the 22 degrees of freedom used in the loop (``0-9,10-16,30-34``: both
hexapods, M1M3 bending modes 1--7 and M2 bending modes 1--5).  The optics
were not being changed during the block, so the spread of each distribution
is mostly the noise of the estimate.

.. figure:: /_static/07_dof_distributions_comparison.png
   :alt: DOF state distributions
   :width: 100%

   Per-DOF state distributions for the 40 visits, comparing Cov=False
   (baseline), SimCov and MeasuredCov.

Key Findings
------------

1. With the measured covariance the DOF distributions are as narrow as, or
   narrower than, with no covariance.

2. With the simulated covariance they are wider than with no covariance for
   nearly every DOF, in several cases by a factor of a few.  The simulated
   matrix tells the estimator that the noise is mostly common to the four
   corners, so it trusts differences between corners; on sky those
   differences carry the local noise that the simulation does not contain.

3. The mean of several DOFs shifts between configurations.  With 40 visits
   of a single block this cannot be separated from the block's own optical
   state.

Limitations
-----------

- The block used for the comparison is one of the 14 blocks the measured
  covariance was built from, so the measured covariance is tested on its own
  data.  This favours it.
- A single block of 40 visits at one pointing and rotator angle.
- The corner order of the simulated file is an assumption.

A follow-up analysis outside this technote repeated the comparison on the
357 good-conditions visits, always building the measured covariance from
nights other than the one being estimated, and expressing the result as
wavefront error over the field.  It found 8 % less noise in the state
estimate with the measured covariance than with none, and about five times
more with the simulated covariance, for any assignment of its blocks to
corners.  Those numbers are quoted here for orientation; the analysis is not
part of the companion notebook.
