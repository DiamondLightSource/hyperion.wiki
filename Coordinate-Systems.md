# Gridscan Coordinate System
The diagram below shows how the coordinate system used in the 3D gridscan relates to the beam and sample loop. The blue arrows indicate the direction of the beam. The red grids represent the grids used during the scan.

![coordinates](https://user-images.githubusercontent.com/46708056/176701633-b93bba62-b2e7-4740-a863-c6b388beb14f.png)

# Motors Coordinate System
The diagram below shows the x,y,z directions of the smargon motor coordinate system.


* x is +ve towards the car park.
* y is +ve towards the ceiling.
* z is +ve towards the detector parallel to the beam.
* The x and y coordinates of the image are also shown, the image feed has x from right to left, y from top to bottom, with the pin to the right of the image

![Untitled Diagram(1) drawio](https://user-images.githubusercontent.com/21142790/206672553-97feb1ff-ef36-402c-a100-b5126e7c3e37.png)

# OAV Image Coordinate System
In the OAV image, the below coordinate system is used. Edge waveforms are flipped upside down relative to the standard x,y of the image. This means we change from the waveform coordinate system to the standard x,y when calculating the distances between the pin centre and the beam centre.
$$y \to (y_{max} - y) \qquad x \to x$$




![image_coords drawio(1)](https://user-images.githubusercontent.com/21142790/206676034-a2fce5b4-1fab-42b9-9efc-11074fad4809.png)



