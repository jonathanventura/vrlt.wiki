Download the example dataset [here.](http://jventura.net/sites/default/files/VillageDataset.zip)

A reconstruction of Branch Street, Arroyo Grande, CA is contained in the village2-11 directory. Also, two iPad videos taken while walking on the sidewalk are included in the iPad directory. The following command-line examples show how to:

* Build the reconstruction using the SfMPipeline tools
* Localize and track the iPad videos using TestLocalizer and TestTracker
* View the results using RenderTrack
* Structure-from-motion reconstruction

These commands should be run from the village2-11 directory.

## Reconstruction ##

### Extracting features ###

usage:

    ExtractSIFT <file in> <file out>

example:

    ExtractSIFT images.xml features.xml

### Matching features ###

usage:

    LinearMatch <file in> <file out> <num neighbors>

example:

    LinearMatch features.xml matches.xml 5

### Organizing matches into tracks ###

usage:

    MakeTracks <file in> <file out>

example:

    MakeTracks matches.xml tracks.xml

### Bootstrapping the reconstruction from two images ###

usage:

    Bootstrap <file in> <file out> <min step>
example:

    Bootstrap tracks.xml bootstrap.xml 3

### Adding the remaining images to the reconstruction ###

usage:

    AddImages <file in> <file out>

example:

    AddImages bootstrap.xml added.xml

### Estimating the normal vectors ###

usage:

    EstimateNormals <file in> <file out>

example:

    EstimateNormals added.xml reconstruction.xml

### Producing a 3D model file -- can be opened in MeshLab ###

usage:

    MakePLY [<name of xml file without .xml>]

example:

    MakePLY reconstruction

## Model-based camera tracking ##

These commands should be run from the VillageDataset directory.

### Localizing some images in a sequence ###

usage:

    TestLocalizer <reconstruction> <query> <step>

example:

    TestLocalizer village2-11 village17.xml 100

### Tracking the complete sequence ###

usage:

    TestTracker <reconstruction> <localized query>

example:

    TestTracker village2-11 localized.xml

### Viewing the tracked sequence ###

usage:

    RenderTrack <reconstruction> <tracked query>

Push p to toggle display of the 3D points.

example:

    RenderTrack village2-11 tracked.xml
