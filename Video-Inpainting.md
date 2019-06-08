![ex_screenshot](https://github.com/Longseabear/GetOutFromMyVideo/blob/master/upload/figure2.jpg?raw=true)

We created the inpainting algorithm with the same structure as the above picture. The mask was propagated to all video frames using the mask received from the client. The mask propagation uses OSVOS (One Shot Video Object Segmentation). Then, the optical flow is calculated by using the mask and the video frame as the input, and then the image completing operation is performed. According to the method described in Bokov and Vatolin paper, the unfilled areas through the optical flow are filled in with a spatial information based inpainting algorithm.

## Propagate the mask of the object to be deleted
We propagate segmentation information through OSVOS network using mask information received from clients. OSVOS proceeds in three stages. First, objects are classified through a convolution neural network (CNN) that learns common image data sets. The results and functions are somewhat similar but are not separated by exact edges or borders. Proceed to the second step to overcome this problem.
The result of the previous step is reclassified through the fully connected network (FCN) learned with the segmented image set. This summarizes the work processes for classification and detection. And completes the segmentation of the specific object selected in the first frame.

## Optical flow-based image inpainting
![ex_screenshot](https://github.com/Longseabear/GetOutFromMyVideo/blob/master/upload/figure9.jpg?raw=true)
The optical flow of 'Bokov and Vatolin' is implemented for optical flow calculation for image compaction. The paper computes the optical flow in the background region except for a specific masked region. We calculated the optical flow by inputting a mask and a frame pair, accumulating it, and using it for image completion. The code was written in Matlab and solved using Fixed-Point Iteration and Successive Over Relaxation (SOR). 


