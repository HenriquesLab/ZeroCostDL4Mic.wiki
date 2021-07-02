The MaskRCNN ZeroCostDL4Mic notebook is currently in beta. To enable bioimaging tasks, the notebook is designed to take as annotation files csv files which can be created from the ROI manager in Fiji/ImageJ. Below is a macro that can be used to export annotations from the ROI manager into a format that is accepted by the notebook.

Please follow these steps to annotate data in Fiji, using this notebook.

1. Open our Annotate_MRCNN_Data macro for Fiji, [download here](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Tools/Annotate_MRCNN_Data.zip).
1. Open the images you wish to annotate in Fiji.
2. Use the Polygon selection tool to outline the objects you wish to segment and add each object to the ROI manager using CTRL + t.
3. Once all the objects are labelled, click on an ROI in the ROI manager and click 'rename'. 
4. Enter the class name of the object you annotated and repeat this for each object on the image.
5. When all objects are annotated, enter the directory you want to save the annotations to, into the first line of the macro.
6. Click Run on the macro. This will save the annotations as a csv file in the directory chosen in 5, and will close the image.
7. Repeat this for all the images you want to annotate.
