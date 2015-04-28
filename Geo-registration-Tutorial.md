VRLT includes apps which help to register a 3D reconstruction with OpenStreetMap data.

1. Using the [OpenStreetMap web interface](http://www.openstreetmap.org/), locate the reconstructed area in the map view.  Click the Export button at the top and click the Export button in the left frame.  The downloaded .xml file contains building outlines for the selected area.

2. The first step of geo-registration is to align the 3D model's up vector with gravity using the EstimateVertical program.  This will finding vertical line segments, estimate the common vertical vanishing point, and rotate the model to match.

3. The next (optional) step is to find the ground plane using EstimateGround.  This program uses a simple heuristic to find the ground plane.  Specifically, it collects the distribution of height values of the point cloud and uses a percentile value of this distribution as the ground height.  The reconstruction is then translated vertically to make the estimate ground coincide with zero height.  Use MakePLY to output a 3D model and check it in MeshLab (use Render->Show Axis to see where the origin is).  The third argument to EstimateGround changes the percentile used to estimate the ground height.

4. Now it is possible to register the reconstruction with OpenStreetMap data using the AlignOSM program.  
