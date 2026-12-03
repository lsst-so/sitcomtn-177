Conclusions and Deliverables
============================

Summary
-------

This technote documents the estimation of a noise covariance matrix for the
OFC ``StateEstimator`` from on-sky stability test data, and a first look at
the state estimates it produces.

Key findings:

1. **A measured covariance exists**: 540 visits in 14 stability blocks
   (22 October -- 9 November 2025) give a positive-definite covariance of
   Z4--Z26 (without Z20 and Z21) at the four corner sensors.

2. **It differs from the simulated, atmosphere-only covariance**: the
   measured variances are larger, the noise is much less shared between
   corners, and it is more strongly coupled between Zernikes of the same
   sensor.

3. **The two give different state estimates**: for the block examined, the
   DOF distributions are as narrow or narrower with the measured covariance
   than with none, and wider with the simulated covariance than with none.
   The simulated covariance should not be used in the loop as it is.

4. **Sample size limits the environment clipping**: bins with fewer visits
   than measured coefficients (84) give singular matrices.  The aggregate
   clipped variant (blur <= 1.25 arcsec, altitude 55--65 degrees, 357
   visits) is positive definite, and gives DOF estimates close to those of
   the unclipped matrix.

5. **What is not shown**: the state-estimate comparison uses 40 visits of
   one block that is also part of the covariance, and nothing here tests
   the closed loop.  All blocks were taken with the camera rotator near
   0 degrees and 12 of the 14 at an elevation of 60 degrees.

Deliverables
------------

Two covariance matrices are provided in YAML format for integration with
``ts_ofc`` and ``ts_mtaos``:

1. **onsky_stability_covariance_all.yaml**: Full covariance built from all
   540 visits of the stability test data (no environment clipping).

2. **onsky_stability_covariance_clipped.yaml**: Aggregate clipped covariance
   built from the 357 good-seeing visits (donut blur <= 1.25 arcsec,
   altitude 55--65 degrees).

Both files are written by the notebook to its output directory
(``covariance_state_estimation/``) and follow the format expected by
``ts_config_mttcs/MTAOS/ofc/noise_covariance/``: 100 × 100, µm², corner
order [R00, R04, R40, R44], Z4--Z28 per corner.  Z20, Z21, Z27 and Z28 are
placeholders (variance 1 µm², no covariance).

Future Work
-----------

- **Held-out evaluation**: compare the estimators on nights that are not in
  the covariance, and in terms of wavefront error rather than per DOF.

- **Closed-loop validation**: run the loop (in simulation, then on sky) with
  and without the measured covariance.

- **More stability data**: at other rotator angles and elevations, and with
  the current wavefront pipeline; more visits also allow narrower condition
  bins.

- **Condition-dependent covariance**: Investigate using different covariance
  matrices based on real-time seeing conditions.

- **Extended Zernike range**: When Z20, Z21 and higher-order Zernike
  measurements (Z27+) become available, update the covariance estimation to
  include them.
