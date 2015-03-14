## Inverse Warping

Forward Warping the source image onto cylindrical surface can lead to holes in the destination image. Thus we use inverse mapping where each pixel in the destination image is mapped to the source image. Bilinear interpolation is used to calculate the colors when the pixel value is inexact.

## Radial Distortion
Thick lens use in cameras can lead to radial distortion. One of the simplified distortion model that is commonly used is

                                    Xd = Xu( 1 + k1*r^2 + k2*r^4)
                                    Yd = Yu( 1 + k1*r^2 + k2*r^4 )

(Xd,Yd) are the distorted image position and (Xu,Yu) are the undistorted correct position. The values (k1,k2) that depends on the camera can be calibrated using some standard techniques.

[[images/algorithm/RD_IP_original.JPG|width=300px|align=left]]  [[images/algorithm/RD_IP_wiki.jpg|width=300px|align=right]]
*Above: Left - Original Image | Right - Image After Radial Distortion Correction and Projection*

## SIFT Feature Detection & RANSAC
We used the VLFeat Library to implement these functions. SIFT Algorithm is used to find keypoints in an image. These keypoints are fed to RANSAC which tries to map the two images.
*Below: Some SIFT features overlaid on the image* 
[[images/algorithm/SIFT.jpg|width=600px|align=center]]
## Image Blending 
We use *edge feathering* to implement blending. It takes the weighted value of intensity of the two images. The weighted values are calculated based on distance the nearest point on edge on each side.

## Image Cropping
Explained in Extras