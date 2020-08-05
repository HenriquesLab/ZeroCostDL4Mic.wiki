YOLOv2 is an object detection network developed by Redmon & Farhadi, which identifies objects in images and draws bounding boxes around them. Here, we have adapted a Keras version of YoloV2. While Yolo can be used for any object detection task, we demonstrate how the notebook can be used on a hand-labelled example dataset of migrating cells where cells are identified as elongated, rounded, dividing or spread-out cells.

## Important disclaimer

Our pix2pix notebook is based on the following paper: 

- [YOLO9000: Better, Faster, Stronger](https://openaccess.thecvf.com/content_cvpr_2017/html/Redmon_YOLO9000_Better_Faster_CVPR_2017_paper.html)

- The original source code of YoloV2 can be found here: https://pjreddie.com/darknet/yolov2/

- In this notebook we use a version of YoloV2 adapted for Keras the source code of which can be found here: https://github.com/experiencor/keras-yolo2

<font size = 4>**Please also cite this original paper when using or developing our notebook.**

## Data required to train YOLOv2

Training an object detection notebook requires a dataset with annotations which means images with objects identified and labelled by a human. To train on a custom dataset such as specific cells types requires hand-annotating a dataset. The training dataset will then consist of the raw images as inputs and as targets the corresponding files containing the coordinates of all the bounding boxes and classifications in a given image. To use this notebook these target files need to be **.xml files in the PASCAL VOC format.** To create such a dataset on custom examples, we used a simple web-tool, [makesense.ai](https://www.makesense.ai/), which allows to upload images (which need to be .jpg or .png format) and label them in a simple GUI.
To replicate this on your own dataset, follow these steps:
1. Go to makesense.ai and click on 'Get Started'
<p align="left">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Makesense_step_1.PNG" width="500" title="Makesense.ai">
</p>

2. Upload your images - click on the main box to browse your files (need to be .png or .jpg, not .tif)
3. When your images are uploaded select 'Object Detection'
<p align="left">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Makesense_step_2.PNG" width="500" title="Upload Data">
</p>


4. Create a labels list with the names of the classes you want to identify in your dataset. You can add these classes by clicking on the '+' in the top left corner. (If you forget something you can always add more labels later by clicking on the ''Update Label Names' on the top and then on '+' in the dialogue box.)
<p align="left">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Makesense_step_5.PNG" width="500" title="Object Detection">
</p>

5. When you have finished your labels list, select 'Going on my own' - and leave the boxes unchecked.
<p align="left">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Makesense_step_8.PNG" width="500" title="Object Detection">
</p>


6. Now you can start labelling your image. Draw bounding boxes with a cursor, and then select the label name, on the right-hand side, by clicking on 'Select Label' and then choosing from the dropdown list.

<p align="left">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Makesense_step_6.PNG" width="500" title="Object Detection">
</p>

7. When all images are labelled to satisfaction, click on 'Export Labels' on the top right and select **A .zip package containing files in VOC XML format**. Leave the other boxes unchecked. Then click export.
<p align="left">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Makesense_step_7.PNG" width="500" title="Object Detection">
</p>

8. The labels will have the name of the original image file with an .xml suffix.

9. Put your source images and target annotations in separate folders, upload them to your drive and you're ready to start with the training.

## Training YOLOv2 in google colab

| Network | Link to example training and test dataset | Direct link to notebook in Colab |
|:-:|:-:|:-:|
| YOLOv2 | [here][Yolov2ZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/YOLOv2_ZeroCostDL4Mic.ipynb) |

or:

To train YOLOv2 in Google Colab:
- Download our <a href="https://github.com/HenriquesLab/ZeroCostDL4Mic/releases">streamlined ZeroCostDL4Mic notebooks</a>
 
- Open Google [Colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true)
- Once the notebook is open, follow the instructions.

[Yolov2ZenodoLink]: https://zenodo.org/record/3941908#.XxrksWMzaV4