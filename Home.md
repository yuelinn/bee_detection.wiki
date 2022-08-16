# Image-based Bee Detection in the Field using Machine Learning

![bees](https://user-images.githubusercontent.com/19858677/183436090-546efb3c-b9a7-4041-9a75-7595eabbac15.png)

## Abstract
Given the important role bees play in our ecosystem,
we would like to be able to quantitatively measure the activity of bees in their natural environment. 



Given that it is possible to take images of bees in a specified location, from the images, it should be possible to automatically count and locate each bee in a given picture. It should also be possible to identify each bee as a honey bee or a bumble bee from the images. 

We collected and labelled a dataset of images of bees in the field for machine learning training. We collected over 5549 images using a static camera, in nadir position over three different types of plants. See [this section on the data collection method](https://github.com/yuelinn/bee_detection/wiki/Dataset##data-collection) for more information on how the data was collected. From the images we collected, we labelled 2670 images by manually with bounding boxes, for 2 types of bees (honey bee vs bumble bee).

We used the data we labelled to train the Neural Network, [YOLOv5](https://github.com/yuelinn/yolov5) to detect honey bees and bumblebees.
Below is the precision-recall curve for the phacelia-rapeseed plants. We achieved a mean Average Precision (mAP) of 0.509 at IoU of 0.5

Using the detections from the machine learning method, YOLOv5, we can perform some analysis of the bees present in the data collected. We propose using "heat maps" to indicate the frequency a location bees were detected in a given image sequence. With the heat map, we can analyse where the bees tend to prefer to go, which may indicate the bees' preference to specific plants.