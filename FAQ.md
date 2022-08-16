Here are some frequently asked questions about this project and my personal response to them.

### Q: Why are you counting bees?


### Q: What are the key current limitations of your method?
**A:**
Currently, the main issue is with the low performance of the YOLOv5. We did not manage to perform any improvements to YOLOv5 and mostly used it directly from the repo. Thus, it is highly likely that some ablation studies or training modifications would improve beyond the current reported performance.
It would also be interesting to look at other object detection methods such as YOLOv7 or CenterNet.


### Q: Are you the first to have done this? What is your novel contribution?
**A:**
+ Compared to the works that I have seen such as [this work on honey bee tracking](https://www.sciencedirect.com/science/article/abs/pii/S0168169919301498), we work with images of bees out in the fields and not images of bees in a controlled environment. 
+ We also do not require prior manual extraction of bee images such as [this work on species identification](https://www.nature.com/articles/s41598-021-87210-1).
+ However, there has been many works related to bee counting, and I did not personally delve too deep into the related works. Thus, it is possible that there exists very similar works out there. If you are working on a similar work, I would be very interested to know about it so feel free to contact me.

### Q: How to use this repo?

### Q: How to replicate your numbers?
