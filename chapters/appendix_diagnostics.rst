Appendix: Diagnostic Plots
==========================

This appendix contains detailed diagnostic plots that support the main
analysis but are not essential for understanding the core results.

Cross-Corner Correlation Analysis
---------------------------------

Pearson correlations between Zernike measurements at different corner
sensors reveal common-mode vs local behavior.

.. figure:: /_static/A01_cross_corner_correlation.png
   :alt: Cross-corner correlation analysis
   :width: 100%

   Cross-corner correlation coefficients for each Zernike mode.
   High correlations indicate common-mode atmospheric or optical effects;
   low correlations indicate local sensor or field-dependent behavior.

.. figure:: /_static/A02_full_correlation_matrix.png
   :alt: Full correlation matrix
   :width: 100%

   Full correlation matrix across all (corner, Zernike) combinations.
   The block structure reflects corner groupings.

Correlation Structure: Simulated vs Measured
--------------------------------------------

Correlation matrices of the simulated and the measured covariance for the
Zernikes shown (Z4--Z15 and Z22), four corners.

.. figure:: /_static/A03_variance_comparison.png
   :alt: Simulated and measured correlation matrices
   :width: 100%

   Simulated (left) and measured (right) correlation matrices.  In the
   simulation the same Zernike is strongly correlated between any two
   corners (the bright diagonals of the off-diagonal blocks).  On sky that
   correlation is weaker and differs from Zernike to Zernike, and the
   correlations between different Zernikes of one corner (for example
   Z11 with Z14 and Z22) are stronger.  The simulation was computed at
   770 nm.

Correlation Structure by Blur Bin
---------------------------------

The measured correlation matrix recomputed for different donut blur bins,
showing how correlation structure changes with seeing conditions.

.. figure:: /_static/A04_correlation_by_blur.png
   :alt: Correlation by blur bin
   :width: 100%

   Correlation matrices for different blur bins compared to the simulated
   reference.

Per-Blur-Bin DOF Distributions
------------------------------

DOF distributions for the unclipped covariance and the per-blur-bin clipped
variants, for the same 40 visits as in the main text.  The bin
1.25 < blur <= 1.5 (76 visits) is included although its matrix is singular;
the bin blur > 1.5 (31 visits) is left out.

.. figure:: /_static/A05_dof_all_blur_bins.png
   :alt: DOF distributions all blur bins
   :width: 100%

   Corner-style overlay of Cov=False, the unclipped covariance and the
   per-blur-bin variants.
