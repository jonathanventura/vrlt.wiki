Download the example dataset [here.](http://jventura.net/sites/default/files/VillageDataset.zip)

A reconstruction of Branch Street, Arroyo Grande, CA is contained in the village2-11 directory. Also, two iPad videos taken while walking on the sidewalk are included in the iPad directory. The following command-line examples show how to:

* Build the reconstruction using the SfMPipeline tools
* Localize and track the iPad videos using TestLocalizer and TestTracker
* View the results using RenderTrack
* Structure-from-motion reconstruction

These commands should be run from the village2-11 directory.

## Reconstruction ##

### Extracting features ###

Usage:

    ExtractSIFT <file in> <file out>

Example:

    ExtractSIFT images.xml features.xml

### Matching features ###

Usage:

    LinearMatch <file in> <file out> <num neighbors>

Example:

    LinearMatch features.xml matches.xml 5

### Organizing matches into tracks ###

Usage:

    MakeTracks <file in> <file out>

Example:

    MakeTracks matches.xml tracks.xml

### Bootstrapping the reconstruction from two images ###

Usage:

    Bootstrap <file in> <file out> <min step>
Example:

    Bootstrap tracks.xml bootstrap.xml 3

### Adding the remaining images to the reconstruction ###

Usage:

    AddImages <file in> <file out>

Example:

    AddImages bootstrap.xml added.xml

### Estimating the normal vectors ###

Usage:

    EstimateNormals <file in> <file out>

Example:

    EstimateNormals added.xml reconstruction.xml

### Producing a 3D model file -- can be opened in MeshLab ###

Usage:

    MakePLY [<name of xml file without .xml>]

Example:

    MakePLY reconstruction

## Model-based camera tracking ##

These commands should be run from the VillageDataset directory.

### Localizing some images in a sequence ###

Usage:

    TestLocalizer <reconstruction> <query> <step>

Example:

    TestLocalizer village2-11 village17.xml 100

### Tracking the complete sequence ###

Usage:

    TestTracker <reconstruction> <localized query>

Example:

    TestTracker village2-11 localized.xml

### Viewing the tracked sequence ###

Usage:

    RenderTrack <reconstruction> <tracked query>

Push p to toggle display of the 3D points.

Example:

    RenderTrack village2-11 tracked.xml
