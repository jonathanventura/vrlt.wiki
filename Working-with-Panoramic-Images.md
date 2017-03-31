The package allows for 3D reconstruction from equirectangular (spherical) panorama images (such as produced by Ricoh Theta and most other panoramic cameras).  Each panoramic image will be un-warped into perspective (pinhole) images for processing in the reconstruction pipeline.

The package assumes that panoramic image width is twice the height (360 degrees horizontally and 180 degrees vertically).

### Image capture ###

Depending on the camera used, you might capture a video or a sequence of images.  If you have a video, you can easily extract frames from it with the following:

    mkdir frames;
    ffmpeg -i video.mp4 -qscale 1 video/DSC%05d.JPG;

### Image un-warping ###

The ExtractImagesSpherical program takes as input a directory of images and outputs un-warped images and a corresponding .xml file.  No calibration is necessary as the parameters of the equi-rectangular projection are inferred from the image size.

    ExtractImagesSpherical <image directory> <begin index> <step> <end index> <file out>

Example usage:

    ExtractImagesSpherical video 0 10 1000 images.xml

This will un-warp images from the video directory.  Images are expected to be named with format `<image directory>/DSC%05d.JPG` .   The `<step>` indicates the step between frames, e.g. the above will take frames 0,10,20,...,1000. 