Using the Matrices
==================

Files
-----

Two covariance matrices are provided in YAML format, in the repository of
this technote under ``notebooks/covariance_state_estimation/``:

1. :download:`onsky_stability_covariance_all.yaml </notebooks/covariance_state_estimation/onsky_stability_covariance_all.yaml>`:
   built from all 540 visits of the stability test data.

2. :download:`onsky_stability_covariance_clipped.yaml </notebooks/covariance_state_estimation/onsky_stability_covariance_clipped.yaml>`:
   aggregate clipped covariance built from 357 visits (donut blur
   <= 1.25 arcsec, altitude 55--65 degrees).

Both follow the layout of ``default_noise_covariance.yaml`` in
``ts_config_mttcs``:

- 100 × 100, in µm²
- blocked by corner sensor in the canonical order [R00, R04, R40, R44],
  with 25 Zernikes (Z4--Z28) per corner
- Z20, Z21, Z27 and Z28 are placeholders: variance 1 µm² and no covariance

How ``ts_ofc`` Reads a Covariance
---------------------------------

This describes ``ts_ofc`` v4.10.0; the noise covariance was added in v4.3.0.

- The controller configuration file may contain the key
  ``noise_covariance_filename``.  The file is read from the folder
  ``noise_covariance/`` of the OFC configuration directory.  Without the
  key, the estimator uses the identity.
- As of ``ts_config_mttcs`` v0.24.1-alpha (``MTAOS/v14``), no controller
  configuration sets the key, and the only file in ``noise_covariance/`` is
  the identity ``default_noise_covariance.yaml``.
- The matrix must have one 25 × 25 block per sensor given to the estimator,
  in the order the sensors are given.  With fewer sensors than blocks the
  estimator falls back to the identity and logs a warning; with more it
  raises an error.
- Only the Zernikes in ``zn_selected`` of the controller configuration are
  used: the estimator takes the corresponding rows and columns of each
  block.

Things to Check Before Use
--------------------------

- **Placeholders.**  If ``zn_selected`` includes Z20, Z21, Z27 or Z28, those
  terms enter with a variance of 1 µm², about 20 to 10⁴ times the measured
  variances, and so with almost no weight.  If the wavefront pipeline now
  provides them, they need a measured covariance instead.
- **Sensor order.**  The blocks are in the canonical order
  [R00, R04, R40, R44].  The sensors must reach the estimator in this same
  order.
- **Wavefront pipeline.**  The matrices describe the Zernikes produced by
  the pipeline that ran in October--November 2025.  A covariance is only
  meaningful for the pipeline that produces the Zernikes it is applied to.
- **Conditions.**  The data are at a rotator angle near 0 and mostly at an
  elevation of 60 degrees, in r and i.
