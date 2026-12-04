.. _validation:

Validation
==========

.. note::

   Placeholder.  The validation of these matrices is a separate study and
   will be reported elsewhere; this section will then point to it.

This technote does not show that using the covariance improves the active
optics loop.  The validation study is meant to answer:

1. **State estimate.**  How much wavefront noise does one state estimate
   carry with no covariance, with the measured covariance and with the
   simulated one, when the covariance is built from nights other than those
   it is applied to?
2. **Choice of matrix.**  Does the environment-clipped matrix do better or
   worse than the one from all visits, and how many visits are needed?
3. **Closed loop.**  Does the loop converge faster, or hold a lower
   steady-state error, with the covariance than without?
4. **Range of validity.**  Does the covariance hold at other rotator angles
   and elevations, and with the current wavefront estimation pipeline?

The main notebook contains a first look at DOF state estimates for one
stability block.  It is shown in the appendix for reference; it is not a
validation, because the block is part of the data the measured covariance
was built from.
