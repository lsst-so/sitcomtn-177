##############################################
Covariance Estimation for AOS Closed-Loop OFC
##############################################

.. abstract::

   This technote documents how a noise covariance matrix of the corner
   wavefront sensor Zernikes was measured for the Optical Feedback Control
   (OFC) system of the Vera C. Rubin Observatory Active Optics System (AOS).
   The matrix describes the visit-to-visit noise of the wavefront
   measurements and can be given to the OFC ``StateEstimator`` to weight
   them.

   Using on-sky stability test data from October--November 2025 (540 visits
   in 14 blocks on 10 nights), we build a covariance matrix from all visits
   and an environment-clipped variant restricted to good seeing and one
   elevation (357 visits).  We describe what the matrices contain, compare
   them with a simulated, atmosphere-only covariance and with a covariance
   measured from full-array-mode donuts, and provide them in YAML format for
   ``ts_ofc`` and ``ts_mtaos``.

   A first test in the state estimator is reported: on nights other than
   those a matrix was built from, a measured covariance lowers the wavefront
   noise of one state estimate by 8 to 20 %, and the gain comes from the
   terms between the Zernikes of one sensor.  Five matrices are recommended
   for the closed-loop tests.  Whether a covariance improves the closed loop
   is not evaluated here; that validation is a separate study.

.. include:: chapters/01_introduction.rst

.. include:: chapters/02_covariance_construction.rst

.. include:: chapters/03_matrix_contents.rst

.. include:: chapters/04_environment_clipped_covariance.rst

.. include:: chapters/05_using_the_matrices.rst

.. include:: chapters/06_validation.rst

.. include:: chapters/07_conclusions.rst

.. include:: chapters/appendix_diagnostics.rst

Related Documentation
=====================

- `SOTN-001: OFC Control Loop Mathematical Description <https://sotn-001.lsst.io>`_
- `ts_ofc documentation <https://ts-ofc.lsst.io>`_
- `ts_config_mttcs repository <https://github.com/lsst-ts/ts_config_mttcs>`_

References
==========

.. bibliography::
