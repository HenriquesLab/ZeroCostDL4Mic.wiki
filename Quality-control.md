**This page is under construction**

# Always evaluate your model

The reliable implementation of DL methods depends on a careful evaluation of the models’ output performance; we call this step quality control (QC). QC is crucial to avoid using models that produce low-quality images and artifacts, especially when they may not be easily identifiable by simple visual assessment. 

All ZeroCostDL4Mic notebook contains a QC section (section 5) that allows the quantitative assessment of newly trained models. The metrics calculated will help the user improve the models created by comparing models trained with different hyperparameters or explore the range of applicability to different data from which it was trained on (generalization).

This section typically has two parts:
* Inspection of the loss function over the number of epochs trained.
* Evaluation of image quality metrics by comparing the model predictions against a ground truth equivalent.

![](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/QCModelChoice_v1.png) 


# Inspection of the loss function

The first performance metrics shown to users are loss curves for model training and validation. They allow users to determine if the model is overfitting during training, identifiable by an increasing divergence between the validation and training loss. This divergence appears if the model learns features specific to the training dataset instead of general features applicable to all similar datasets, therefore preventing it from generalizing to unseen data, a common problem for deep neural networks.

![](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/ErrorCurve_v2.png)

The author of CycleGAN and pix2pix does not recommend the visual inspection of the loss function curves to evaluate the training quality achieved with these networks. Therefore, these training curves are not displayed in the pix2pix and CycleGAN notebooks. These informations are however saved in a log file (in the same folder as the trained model) and can easily be accessed after the training is completed.


# Evaluation of image quality metrics

However, even a model that fits well with the validation data can produce unwanted results when used on unseen data, ultimately making the model unreliable. These issues are identifiable by comparing the predictions from unseen data to the equivalent ground-truth data. The metrics used in individual notebooks vary to reflect the differences in the type of data these models operate with. 

For networks producing a grey-scale image, e.g. CARE, Noise2Void, U-Net, and Label-free prediction (fnet), the metrics used are SSIM (Structural similarity) and RSE (Root Square Error). 

For networks producing a binary or semantic image, e.g., StarDist, the metric used is IoU (intersection over union). The YOLOv2 notebook uses the mean average precision score (mAP) as in Everingham et al., reflecting the validity of the bounding box positions and the corresponding classification. More information on how these metrics are implemented can be found in the ZeroCostDL4Mic manuscript.

![](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/QCmaps_v2.png)

In the pix2pix and CycleGAN notebooks, the model checkpoints are saved every five epochs; the QC section helps to identify the best checkpoint to use and retrieves the corresponding optimal model. Specifically, these QC sections allow the user to perform predictions using all the saved checkpoints and estimate the quality of these predictions by comparing them to the provided ground truth images using the SSIM metrics.


# Quality metrics used in the notebooks

## The SSIM (structural similarity) map

The SSIM metric is used to evaluate whether two images contain the same structures. It is a normalized metric and an SSIM of 1 indicates a perfect similarity between two images. Therefore for SSIM, the closer to 1, the better. The SSIM maps are constructed by calculating the SSIM metric in each pixel by considering the surrounding structural similarity in the neighborhood of that pixel (currently defined as a window of 11 pixels and with Gaussian weighting of 1.5-pixel standard deviation, see our Wiki for more info). 

**mSSIM** calculated in the notebooks is the SSIM value calculated across the entire window of both images.


## The RSE (Root Squared Error) map

This is a display of the root of the squared difference between the normalized predicted and target or the source and the target. In this case, a smaller RSE is better. A perfect agreement between target and prediction will lead to an RSE map showing zeros everywhere (dark).

**NRMSE (normalized root mean squared error)** gives the average difference between all pixels in the images compared to each other. Good agreement yields low NRMSE scores.

**PSNR (Peak signal-to-noise ratio)** is a metric that gives the difference between the ground truth and prediction (or source input) in decibels, using the peak pixel values of the prediction and the MSE between the images. The higher the score the better the agreement.

## Intersection over Union

The **Intersection over Union** metric is a method that can be used to quantify the percent overlap between the target mask and your prediction output. **Therefore, the closer to 1, the better the performance.** This metric can be used to assess the quality of your model to accurately predict segmentation. 

## mAP score, Precision and Recall

These scores are available in the YOLOv2 notebook. If you want to read in more detail about these scores, we recommend [this brief explanation](https://medium.com/@jonathan_hui/map-mean-average-precision-for-object-detection-45c121a31173).

**mAP score:** This refers to the mean average precision of the model on the given dataset. This value gives an indication of how precise the predictions of the classes on this dataset are when compared to the ground-truth. Values closer to 1 indicate a good fit.

**Precision:** This is the proportion of the correct classifications (true positives) in all the predictions made by the model.

**Recall:** This is the proportion of the detected true positives in all the detectable data.




