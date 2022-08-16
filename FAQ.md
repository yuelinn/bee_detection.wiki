Here are some frequently asked questions about this project and my personal response to them.

### Q: Why are you detecting bees in single images (as opposed to tracking bees in videos)?
**A:**
By presenting capabilities to detect bees in a single image, we will be able to later extend our work to 
tracking bees in image sequences with shorter interval times (aka videos) but this remains as future work. 
By tracking bees in videos, we would be better able to count the number of bees at a place for a given time period since we will not double-count a bee which appears in multiple images. However, in data collection, capturing images gives better resolution which can help the training of the neural network, which can later be used to detect bees in videos for tracking-by-detection methods (ie, high resolution data is better for training and labelling). Hence, we decided to collect image data instead of video data.

### Q: What are the key current limitations of bee detection presented?
**A:**
Currently, the main issue is with the low performance of the YOLOv5. We did not manage to perform any improvements to YOLOv5 and mostly used it directly from the repo. Thus, it is highly likely that some ablation studies or training modifications would improve beyond the current reported performance.
It would also be interesting to look at other object detection methods such as YOLOv7 or CenterNet.
As there is a very large performance drop, we will have to look into domain adaptation or domain generalisation methods so that our method can be used to detect bees on different plants.

### Q: Are you the first to have done this? What is your novel contribution?
**A:**
Compared to the works that I have seen such as [this work on honey bee tracking](https://www.sciencedirect.com/science/article/abs/pii/S0168169919301498), we work with images of bees out in the fields and not images of bees in a controlled environment. 
We also do not require prior manual extraction of bee images such as [this work on species identification](https://www.nature.com/articles/s41598-021-87210-1).
However, there has been many works related to bee counting, and I did not personally delve too deep into the related works. Thus, it is possible that there exists very similar works out there. If you are working on a similar work, I would be very interested to know about it so feel free to contact me.

### Q: How to replicate your numbers?
**A:**
We provide the job scripts we used to train our YOLOv5 neural network. You can get our data by emailing me at linn.chong@uni-bonn.de. With these, you should be able to run the training and testing of YOLOv5 to replicate our numbers.

### Q: How to use this repo?
**A:**
This repo provides documentation and auxilary scripts which we used throughout our project. If you are looking for the actual code used for training, please see [our fork of YOLOv5](https://github.com/yuelinn/yolov5) instead.