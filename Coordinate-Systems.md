# Gridscan Coordinate System
The diagram below shows how the coordinate system used in the 3D gridscan relates to the beam and sample loop. The blue arrows indicate the direction of the beam. The red grids represent the grids used during the scan.

![coordinates](https://user-images.githubusercontent.com/46708056/176701633-b93bba62-b2e7-4740-a863-c6b388beb14f.png)

# Motors Coordinate System
The diagram below shows the x,y,z directions of the smargon motor coordinate system. The smargon y, z axes change with the $\omega$. x,y,z are measured in millimetres.


* The pin runs from -ve x to +ve x
* y is +ve towards the ceiling when $\omega = 0$.
* z is +ve towards the detector/oav and parallel to the beam when $\omega = 0$.
* The x and y coordinates of the image are also shown, the image feed has x from left to right, y from top to bottom, with the pin to the right of the image.
* $\omega$ rotates from the y axis at $omega = 0$ (the floor to ceiling).

### $\omega = 0$

![Untitled Diagram(1) drawio(1)](https://user-images.githubusercontent.com/21142790/207301740-b8d62a18-bf9d-4da8-a151-a53c8ac52b8d.png)


### $\omega = \alpha$

![Untitled Diagram(1) drawio(3)](https://user-images.githubusercontent.com/21142790/207302310-2657d82a-dcaf-4495-b4ce-c713f06a5759.png)




# OAV Image Coordinate System
In the OAV image the below coordinate system is used (with units in pixels). 

![Untitled Diagram drawio](https://user-images.githubusercontent.com/21142790/207297611-f67dfc25-a3a5-4ade-a1e7-28b54a136fa6.png)

## Conversion Between OAV Image and Smargon
At $\omega = 0$, $x$ and $y$ in the camera are antiparallel to $x$ and $y$ in the smargon. $y$ in the camera are is parallel to $z$ of the smargon at $x$ = $\frac{\pi}{2}$. Then to convert from the camera to smargon coordinate systems we map

$$x_\text{smargon} = -x, \quad y_\text{smargon} = -y\cos(\omega),\quad z_\text{smargon} = y sin(\omega).$$


