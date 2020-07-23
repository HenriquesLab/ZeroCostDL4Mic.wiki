YoloV2 is an object detection network developed by Redmon & Farhadi, which identifies objects in images and draws bounding boxes around them. Here, we have a adapted a keras version of YoloV2. While Yolo can be used for any object detection task, we demonstrate how the notebook can be used on a hand-labelled example dataset of migrating cells where cells are identified as elongated, rounded, dividing or interphase cells and background or dead cells are identified as debris.

## Important disclaimer

Our pix2pix notebook is based on the following paper: 

- [YOLO9000: Better, Faster, Stronger](https://openaccess.thecvf.com/content_cvpr_2017/html/Redmon_YOLO9000_Better_Faster_CVPR_2017_paper.html)

- The original source code of YoloV2 can be found here: https://pjreddie.com/darknet/yolov2/

- In this notebook we use a version of YoloV2 adapted for keras the source code of which can be found here: https://github.com/experiencor/keras-yolo2

<font size = 4>**Please also cite this original paper when using or developing our notebook.**

## Data required to train YoloV2

Training an object detection notebook requires a dataset with annotations which means images with objects identified and labelled by a human. To train on a custom dataset such as specific cells types requires hand-annotating a dataset. The training dataset will then consist of the raw images as inputs and 
as targets the corresponding files containing the coordinates of all the bounding boxes and classifications in a given image. To use this notebook these target files need to be **.xml files in the PASCAL VOC format.** To create such a dataset on custom examples, we used a simple web-tool, [makesense.ai](https://www.makesense.ai/), which allows to upload images (which need to be .jpg or .png format) and label them in a simple GUI.
To replicate this on your own dataset, follow these steps:
1. Go to makesense.ai and select 'object detection'
2. Click on 'Get Started'
3. Upload your images - click on the main box to browse your files (need to be .png or .jpg, not .tif)
4. Select 'Going on my own' - Leave the boxes unchecked.
5. Click on Select Label, and type the class label that you would like to use for your first annotation.
6. To add new labels, click on 'Select Label' again and click on '+' to type a new label. After adding your labels they will appear in a dropdown list on the right, which you should use to select the labels for all following bounding boxes.
7. When all images are labelled to satisfaction, click on 'export labels' on the top right and select **A .zip package containing files in VOC XML format**. Then click export.
8. The labels will have the name of the original image file with an .xml suffix.
9. Put your source images and target annotations in separate folders, upload them to your drive and you're ready to start with the training.
