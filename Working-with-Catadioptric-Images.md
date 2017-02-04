The package allows for direct handling of catadioptric images (such as Kogeto Dot, Sony Bloggie) for 3D reconstruction.  Each catadioptric image will be un-warped into perspective (pinhole) images for processing in the reconstruction pipeline.

### Calibration ###

First, the camera needs to be calibrated.  For this, the [OCamCalib](https://sites.google.com/site/scarabotix/ocamcalib-toolbox) MATLAB Toolbox can be used.

OCamCalib will produce a text file with the calibration parameters.  This calibration file will be used in the following step.

### Image un-warping ###

