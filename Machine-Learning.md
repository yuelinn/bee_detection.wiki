# Bee detection with YOLOv5 

## Method
We used the data we labelled to train the Neural Network, [YOLOv5](https://github.com/yuelinn/yolov5) to detect honey bees and bumblebees. We forked this code from [ultralytics](https://github.com/ultralytics/yolov5), which is an implementation of [YOLOv4](https://arxiv.org/abs/2004.10934) with PyTorch.

The workflow is as shown in the figure below. The YOLOv5 neural network takes in a RGB image as input, and outputs the bounding boxes and bee type of each detected bee. 

![image](https://user-images.githubusercontent.com/19858677/184860857-427dc8d8-15fd-45a7-b4bf-4661e049f2f0.png)

### Training details
We trained YOLOv5 with the following settings:


| Hyperparameter | Value |
|---|---|
| Model size | Medium |
| Batch size | 8 |
| Maximum epochs | 300 |
| Input image size | 1280 |

 
## Results and Discussions
Below are some examples of correctly detected bees:
![image](https://user-images.githubusercontent.com/19858677/184861054-7d70d23e-321f-42a6-a265-8871a146a679.png)

All metrics presented in this section were calculated using the evaluation scripts from the ultralytics YOLOv5 repo. We used the confidence threshold of 0.001 for all calculations. 

We randomly selected a small amount of the phacelia-weed and clover images and labelled them for a test set. We found that there were no bumblebees present in the randomly selected images of clover plants, hence there is no true positives for bumblebees in the clover test set.

The table below shows the performance of YOLOv5 on the 3 plants. We present 2 types of metrics: (1) missed bees and (2) "not bees". The missed bees case encompasses false negatives where the YOLOv5 failed to detect the bee in the image. It also includes a small percentage of misclassified bees. The "not bees" cases represent the times when YOLOv5 detects a bee when there is none.
Refer to [the section on confusion matrices](#confusion-matrices) for the raw counts.

| Phacelia-rapeseed | Phacelia-weed | Clover |
|-- | -- | -- | 
| Honey bees missed | 33 % | 51 % | 67 % |
| Bumblebees missed | 18 % | 24 % | N.A. |
| “Not bees” | 26 % | 48 % | 16 % |

The YOLOv5 neural network was only trained with images of phacelia-rapeseed. Hence, we see as expected, a lower performance on the phacelia-weed and even lower performance on clovers. Note that the lower number of "not bees" in the clover set is most likely due to the lower number of bees YOLOv5 outputs, and is not necessarily an indication that the network is better performing. 


### Precision-Recall curve 
Below is the precision-recall curve for the phacelia-rapeseed plants. We achieved a mean Average Precision (mAP) of 0.509 at IoU of 0.5.
![image](https://user-images.githubusercontent.com/19858677/184873953-be0c9753-07e8-4a64-ba01-87b563d73a87.png)


### Confusion matrices
We present the confusion matrices of test sets from the 3 plant types. Unlike typical confusion matrices, the numbers presented are before normalisation. This is to highlight the difference in the sizes of the test set which is important to note.

Phacelia-rapeseed Confusion Matrix:
| | True honey bee | True bumblebee | True "unknown bee" | Background |
-- |-- | -- | -- | --|
**Predicted honeybee** |168 | 7 | 4 | 61 |
**Predicted bumblebee** | 8 | 210 | 5 | 42 |
**Predicted "unknown bee"** | 7 | 3 | 5 | 10 |
**Predicted background** |68 | 37 | 41 |  |

Phacelia-weed Confusion Matrix:
| | True honey bee | True bumblebee | True "unknown bee" | Background |
-- |-- | -- | -- | --|
**Predicted honeybee** | 39 | 0 | 3 | 35
**Predicted bumblebee** |1 | 13 | 0 | 9
**Predicted "unknown bee"** | 0 | 0 | 0 | 1
**Predicted background** |40 | 4 | 10 | 


Clover Confusion Matrix:
| | True honey bee | True bumblebee | True "unknown bee" | Background |
-- |-- | -- | -- | --|
**Predicted honeybee** |21 | 0 | 0 | 2
**Predicted bumblebee** |0 | 0 | 0 | 2
**Predicted "unknown bee"** | 0 | 0 | 0 | 0
**Predicted background** |42 | 0 | 11 | 


