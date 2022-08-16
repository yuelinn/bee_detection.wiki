# Analysis of machine learning results with heat maps
Using the detections from the machine learning method, YOLOv5, we can perform some analysis of the bees present in the data collected. We propose using "heat maps" to indicate the frequency a location bees were detected in a given image sequence. With the heat map, we can analyse where the bees tend to prefer to go, which may indicate the bees' preference to specific plants.

We are able to perform the heat map analysis since we collected image data using a stationary rig over a period of time. Thus, we are able to map the locations where the bees were detected in the image sequence, to the plants that can be seen in the images.


## Creation of the heat maps
The following were the steps taken to create the heat maps:
1. **Bee detection.** Using the machine learning methods describe in [the section on Machine Learning](https://github.com/yuelinn/bee_detection/wiki/Machine-Learning), the location of the bees in each image was obtained. The geometric center of the bounding box detected was used to denote the location of the bee in the image coordinate frame.
2. **Histogram binning.** A 2D histogram was generated with the number of bees detected in a given location.
3. **Gaussian filter.** A Gaussian filter is applied to the 2D histogram. This step is necessary since the location of the bees may not be very accurate.
4. **Overlay heat map onto RGB image.** To map the information from the heat map to the plants, the the heat map was overlaid onto an RGB image of the plants. 

## Examples of heat maps
Below are heat maps generated for the 3 types of plants. Blue indicates a lower frequency of bees detected in the given location and deep red indicates a higher frequency of bees detection in the given location.

Heat map for Phacelia-rapseed:
![image](https://user-images.githubusercontent.com/19858677/184887282-c2e7cab9-194a-4d5f-979e-0c723ad557ca.png)
Heat map for Phacelia-weed:
![image](https://user-images.githubusercontent.com/19858677/184887341-be111e76-f3ca-4c8c-b502-884f8b14d107.png)
Heat map for clovers:
![image](https://user-images.githubusercontent.com/19858677/184887487-496a4065-1c2a-411f-beea-412028d5404c.png)
