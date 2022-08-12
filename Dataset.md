# Bee Detection Dataset 


We collected and labelled a dataset of images of bees for machine learning training. 
We collected the images using a static camera, position in nadir over several different types of plants.
See [this section](##data-collection) for more information on how the data was collected. 
We labelled the images by manually with bounding boxes, for 2 types of bees (honey bee vs bumble bee).
See [this section](##data-labelling) for more information on how the data was labelled.

To download our dataset, please contact Linn (linn.chong@uni-bonn.de).


## Data distribution

| Plants  | # images total | # images labelled  | # bounding boxes  | % honey bees | % bumble bees  | Additional Notes |
|---|---|---|---|---|---|---|
| Phacelia & rapeseed  |   |   |   |   |   |   |
| Phacelia & weeds |   |   |   |   |   |   |   
| Clover  |   |   |   |   |   |   |   



## Data Collection 
Location of data collection: Katzenburgweg 11, 53115 Bonn


Adjustable height up to 3 meters. 
Maintain approximately 60 cm from the top of plant canopy.
Camera: RICOH 


<p align="center">
  <img width="460" src="https://user-images.githubusercontent.com/19858677/183496196-511741d6-a2e4-4bee-9884-a34e6f0cbe43.png"><br>
  Camera setup used to collect image data. 
</p>








## Data Labelling
CVAT 
unknown bees 
challenge of identifying bees from mimicary insects 
yolo format (text file, same name as image, for each bounding box, new line with the params ... )