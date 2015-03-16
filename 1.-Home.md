# Introduction
This project is an implementation of a Panoramic Mosaic Stitching. This documentation will walk you through the various stages of basic implementation, extra features added to the project and results and experiments ran in order to get the final image.

# Algorithm
1. __Cylindrical projection__
2. __SIFT and RANSAC__ to find translation between image pairs
4. __Blend__ image-by-image into a final canvas
6. __Cropping__

# Additional Features
1. __Exposure Correction__
2. __*"Hill Cropper"*__ - an intelligent cropping algorithm
3. __Pyramid Blending__
3. __Distortion parameter estimation__ - we estimated the distortion parameters k1 and k2 of our personal camera by running the OpenCV camera calibration program. These parameters were used to correct radial distortion in our Tenney Park panorama.

# Panorama viewer

An interactive view of our panorama of Tenney Park can be found [here](http://boon-www.cs.wisc.edu/panorama/tenneyPanorama.html).