
## Method
We used the data we labelled to train the Neural Network, [YOLOv5](https://github.com/yuelinn/yolov5). We forked this code from [ultralytics](https://github.com/ultralytics/yolov5), which is an implementation of [YOLOv4](https://arxiv.org/abs/2004.10934).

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

 
## Metrics and performance
Below are some examples of correctly detected bees:
![image](https://user-images.githubusercontent.com/19858677/184861054-7d70d23e-321f-42a6-a265-8871a146a679.png)


confusion matrix
p-r curve 
