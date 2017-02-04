The package allows for direct handling of catadioptric images (such as Kogeto Dot, Sony Bloggie) for 3D reconstruction.  Each catadioptric image will be un-warped into perspective (pinhole) images for processing in the reconstruction pipeline.

### Image capture ###

Depending on the camera used, you might capture a video or a sequence of images.  If you have a video, you can easily extract frames from it with the following:

    mkdir frames;
    ffmpeg -i video.mp4 -qscale 1 video/DSC%05d.JPG;

### Calibration ###

First, the camera needs to be calibrated.  For this, the [OCamCalib](https://sites.google.com/site/scarabotix/ocamcalib-toolbox) MATLAB Toolbox can be used.

OCamCalib will produce a text file with the calibration parameters.  This calibration file will be used in the following step.

### Image un-warping ###

The ExtractImagesCatadioptric program takes as input an OCamCalib calibration file and a set of images, and outputs un-warped images and a corresponding .xml file.

    ExtractImagesCatadioptric <ocam file> <image directory> <begin index> <step> <end index> <file out>

Example usage:

    ExtractImagesCatadioptric calib.txt video 0 10 1000 images.xml

This will read calibration from calib.txt and un-warp images from video directory.  Images are expected to be named with format `<image directory>/DSC%05d.JPG` .   The `<step>` indicates the step between frames, e.g. the above will take frames 0,10,20,...,1000. 

Note that the image un-warping might need to be tweaked for your particular camera and lens.  The relevant lines to change are in `main()`:

    int base_height = 768;

    cv::Size sz( base_height * 2, base_height * .6 );
    
The `sz` is the size of the output pinhole images.  You might need to change this in order to get good coverage of your particular catadioptric images.