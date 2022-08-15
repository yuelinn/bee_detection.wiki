# Bee Detection Dataset 


We collected and labelled a dataset of images of bees in the field for machine learning training. 
We collected over XXX images using a static camera, position in nadir over three different types of plants.
See [this section on the data collection method](##data-collection) for more information on how the data was collected. 
From the images we collected, we labelled XXX images by manually with bounding boxes, for 2 types of bees (honey bee vs bumble bee).
See [this section on the data labelling](##data-labelling) for more information on how the data was labelled.

To download our dataset, please contact Linn (linn.chong@uni-bonn.de).

Some examples of the bees in our dataset:
![bees](https://user-images.githubusercontent.com/19858677/183436090-546efb3c-b9a7-4041-9a75-7595eabbac15.png)




## Metadata



The table below shows some key 
| Plants  | Total number of images | Number of images labelled <sup>1</sup>  | Number of bounding boxes  | Percentage of bumble bees <sup>2</sup> | Percentage of honey bees <sup>2</sup> |  
|---|---|---|---|---|---|
| Phacelia & rapeseed  |  2566 | 2566  |  5927 | 46.60%  |  44.17% |   
| Phacelia & weeds | 1523  |  52 |   |   |   |   
| Clover  | 1460  | 52  |   |   |   |   

<sup>1</sup> "# images labelled" refer to the total number of images that was manually gone through. This includes a very small percentage of images with no bees in them. 

<sup>2</sup> The percentages of honey bees and bumble bees do not add up to 100% because there is a "third class" which mark "unknown bees". The bees that are labelled as "unknown bees" can be identified as bees but cannot be differentiated between a honey bee or a bumble bee.



For the labelled "Phacelia & rapeseed" data, we randomly generated the train-val-test splits.  Distribution of this split is as follows:
| Subset  |  Number of images  | Percentage of bumble bees  | Percentage of honey bees |  Percentage of bounding boxes in subset |
|---|---|---|---|---|
| Train set  | 2053  | 47.12%  | 43.73%  |  80.72% |
| Validation set | 256  | 44.31%  | 46.38%  |   9.79% |
| Test set  | 257  |  44.58% |  45.65% | 9.50% |


On average, there are 2.31 bees per image in the "Phacelia & rapeseed" dataset.
All images are of size 4608 pixels by 3456 pixels. 

## Data Collection 
Location of data collection: Katzenburgweg 11, 53115 Bonn


Adjustable height up to 3 meters. 
Maintain approximately 60 cm from the top of plant canopy.
Camera: RICOH 
Interval shooting of 10 seconds (for phacelia-rapeseed) and XXX s (for clover and phacelia-weed)

<p align="center">
  <img width="460" src="https://user-images.githubusercontent.com/19858677/183496196-511741d6-a2e4-4bee-9884-a34e6f0cbe43.png"><br>
  Camera setup used to collect image data. 
</p>


We collected data over 
Difference in appearances of the plants

![image](https://user-images.githubusercontent.com/19858677/184385967-bbee5d21-feb4-455d-92d3-341b1d85b731.png)




## Data Labelling
CVAT 
unknown bees 
challenge of identifying bees from mimicary insects 
yolo format (text file, same name as image, for each bounding box, new line with the params ... )