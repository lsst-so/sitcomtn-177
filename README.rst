.. image:: https://img.shields.io/badge/sitcomtn--177-lsst.io-brightgreen.svg
   :target: https://sitcomtn-177.lsst.io
.. image:: https://github.com/lsst-sitcom/sitcomtn-177/workflows/CI/badge.svg
   :target: https://github.com/lsst-sitcom/sitcomtn-177/actions/

##############################################
Covariance Estimation for AOS Closed-Loop OFC
##############################################

SITCOMTN-177
============

This technote documents how a noise covariance matrix of the corner
wavefront sensor Zernikes was measured from on-sky stability test data for
the Optical Feedback Control (OFC) system of the Vera C. Rubin Observatory
Active Optics System (AOS): data, detrending, construction,
environment-clipped variants, what the matrices contain and how they compare
with a simulated covariance and with covariances from full-array-mode
donuts.  The matrices are provided in YAML format.  A first test of the
matrices in the state estimator and the matrices recommended for the
closed-loop tests are given; whether a covariance improves the closed loop
is not evaluated here, that validation is a separate study.

The notebooks in the ``notebooks/`` directory contain the analysis, and the
exported matrices are in ``notebooks/covariance_state_estimation/``.  The
simulated covariance ``covM86.mat`` (provided by Bo Xin) and the covariance of
full-array-mode donut pairs ``intrinsic_cov_edge.parquet`` (provided by Aaron
Roodman) are in ``notebooks/``, with ``fam_region_residuals.csv``, derived
from the products of his study.  ``covariance_matrix_contents.ipynb`` also
writes three matrices for the validation tests into
``notebooks/covariance_state_estimation/`` (the clipped matrix without the
terms between corners, and the two full-array-mode matrices).  The
Python package (``lsst.sitcom.tn177``) is an empty placeholder.

For further context, see `ts_ofc <https://github.com/lsst-ts/ts_ofc>`_ and
`ts_mtaos <https://github.com/lsst-ts/ts_mtaos>`_.

**Links:**

- Publication URL: https://sitcomtn-177.lsst.io
- Alternative editions: https://sitcomtn-177.lsst.io/v
- GitHub repository: https://github.com/lsst-sitcom/sitcomtn-177
- Build system: https://github.com/lsst-sitcom/sitcomtn-177/actions/


Build this technical note
=========================

You can clone this repository and build the technote locally if your system has Python 3.11 or later:

.. code-block:: bash

   git clone https://github.com/lsst-sitcom/sitcomtn-177
   cd sitcomtn-177
   make init
   make html

Repeat the ``make html`` command to rebuild the technote after making changes.
If you need to delete any intermediate files for a clean build, run ``make clean``.

The built technote is located at ``_build/html/index.html``.

Publishing changes to the web
=============================

This technote is published to https://sitcomtn-177.lsst.io whenever you push changes to the ``main`` branch on GitHub.
When you push changes to a another branch, a preview of the technote is published to https://sitcomtn-177.lsst.io/v.

Editing this technical note
===========================

The main content of this technote is in ``index.rst`` (a reStructuredText file).
Metadata and configuration is in the ``technote.toml`` file.
For guidance on creating content and information about specifying metadata and configuration, see the Documenteer documentation: https://documenteer.lsst.io/technotes.

Installing as a Python package
==============================

The notebooks in the ``./notebooks`` folder use the code in the ``./python`` folder as a package. You will need to install this package using EUPS. Here are the steps:

.. code-block:: bash

   # Declare the package
   eups declare lsst_sitcom_tn177 v1 -r $PATH_TO_THIS_REPO/sitcomtn-177

   # Install it
   setup lsst_sitcom_tn177

   # Test it
   python -c "import lsst.sitcom.tn177; print(lsst.sitcom.tn177.__version__)"

The last command line should print the package version. It is OK if it prints ``?``, since versioning might not be fully implemented yet.

If you are running the notebooks in Nublado, you will have to update the ``$HOME/notebooks/.user_setups`` file with the same lines above.
