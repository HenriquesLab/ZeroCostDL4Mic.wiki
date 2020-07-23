YoloV2 is an object detection network developed by Redmon & Farhadi, which identifies objects in images and draws bounding boxes around them. Here, we have a adapted a keras version of YoloV2. While Yolo can be used for any object detection task, we demonstrate how the notebook can be used on a hand-labelled example dataset of migrating cells where cells are identified as elongated, rounded, dividing or interphase cells and background or dead cells are identified as debris.

## Important disclaimer

Our pix2pix notebook is based on the following paper: 

- [YOLO9000: Better, Faster, Stronger](https://openaccess.thecvf.com/content_cvpr_2017/html/Redmon_YOLO9000_Better_Faster_CVPR_2017_paper.html)

- The original source code of YoloV2 can be found here: https://pjreddie.com/darknet/yolov2/

- In this notebook we use a version of YoloV2 adapted for keras the source code of which can be found here: https://github.com/experiencor/keras-yolo2

<font size = 4>**Please also cite this original paper when using or developing our notebook.**