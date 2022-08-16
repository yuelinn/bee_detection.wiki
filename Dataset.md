# Bee Detection Dataset 


We collected and labelled a dataset of images of bees in the field for machine learning training. 
We collected over 5549 images using a static camera, in nadir position over three different types of plants.
See [this section on the data collection method](##data-collection) for more information on how the data was collected. 
From the images we collected, we labelled 2670 images by manually with bounding boxes, for 2 types of bees (honey bee vs bumble bee).
See [this section on the data labelling](##data-labelling) for more information on how the data was labelled.

To download our dataset, please contact Linn (linn.chong@uni-bonn.de).

Some examples of the bees in our dataset:
![bees](https://user-images.githubusercontent.com/19858677/183436090-546efb3c-b9a7-4041-9a75-7595eabbac15.png)




## Metadata

The table below shows the number of images collected and labelled. We label only a small amount of phacelia & weed and clover images as we only use them for testing and not training.

| Plants  | Total number of images | Number of images labelled<sup>1</sup>  |
|---|---|---|
| Phacelia & rapeseed  |  2566 | 2566  |
| Phacelia & weeds | 1523  |  52 | 
| Clover  | 1460  | 52  |  

<sup>1</sup> "# images labelled" refer to the total number of images that was manually gone through. This includes a very small percentage of images with no bees in them. 

We collected data over 3 different plant plots, and the figure below shows the difference in appearances of the 3 plant plots.
![image](https://user-images.githubusercontent.com/19858677/184385967-bbee5d21-feb4-455d-92d3-341b1d85b731.png)


For the labelled "Phacelia & rapeseed" data, we randomly generated the train-val-test splits.  Distribution of this split is as follows:
| Subset  |  Number of images  | Percentage of bumble bees  | Percentage of honey bees |  Percentage of bounding boxes in subset |
|---|---|---|---|---|
| Train set  | 2053  | 47.12%  | 43.73%  |  80.72% |
| Validation set | 256  | 44.31%  | 46.38%  |   9.79% |
| Test set  | 257  |  44.58% |  45.65% | 9.50% |


On average, there are 2.31 bees per image in the "Phacelia & rapeseed" dataset.
All images are of size 4608 pixels by 3456 pixels. 

## Data Collection 

We collected data at the fields of Katzenburgweg 11, 53115 Bonn. The setup we used to collect data is as shown in the figure below:
 
<p align="center">
  <img width="
Difference in appearances of the plants
460" src="https://user-images.githubusercontent.com/19858677/183496196-511741d6-a2e4-4bee-9884-a34e6f0cbe43.png"><br>
  Setup used to collect image data. 
</p>

We used two identical setup as shown in the figure above for data collection. Data of the phacelia-weed and clovers were collected concurrently.

The height of the arm where the camera is mounted is adjustable up to the maximum of 3 meters. We adjusted the height to be approximately 60 cm above the plant canopy during data collection. We used the digital camera RICOH WG-70 to capture the images.

The images were capture at every 10 seconds for phacelia-rapeseed plants, and 20 seconds for clover and phacelia-weed plants. 


## Data Labelling

The data collected was then labelled using the offline [CVAT tool](https://github.com/openvinotoolkit/cvat). 
There were 2 main cases where labelling was difficult:
1. **The cases where the bees could not be identified as a honey bee or a bumblebee, but is definitely a bee.** For these cases, we created an additional label, "unknown bees", which could be treated as special cases during training and testing.
2. **The case where insects look like a bee but is not a bee.** For these cases, we ignore the insect and do not label it.

We exported the data with the [CVAT YOLO format](https://openvinotoolkit.github.io/cvat/docs/manual/advanced/formats/format-yolo/). 
