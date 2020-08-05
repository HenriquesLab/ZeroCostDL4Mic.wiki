# U-Net:

**U-Net** is an encoder-decoder architecture originally used for image segmentation. The first half of the U-Net architecture is a downsampling convolutional neural network which acts as a feature extractor from input images. The other half upsamples these results and restores an image by combining results from downsampling with the upsampled images. This page contains information to help you train Unet in google colab using your own images.

## Important disclaimer
U-Net was described in the following papers:

- [**U-Net: Convolutional Networks for Biomedical Image Segmentation** by *Olaf Ronneberger, Philipp Fischer and Thomas Brox*](https://arxiv.org/abs/1505.04597)
- [**U-Net: deep learning for cell counting, detection, and morphometry** by *Thorsten Falk et al.*](https://www.nature.com/articles/s41592-018-0261-2)

U-Net original code and documentation is freely available in [github](https://github.com/zhixuhao/unet) 

**Please also cite these original papers when using U-Net with our notebook.**

## Data required to train U-Net 

To train U-Net network you need matching images of input (8-bit TIF) and masks (8-bit TIF). Additionally, the masks within the training dataset should have values being either **0** or **255**.

<p align="center">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/wiki unet.png" width="500" title="U-net training data example">
</p>

### Sample preparation and image acquisition

As an example dataset to train U-Net in our notebook, we are using the dataset the original U-Net was designed for which are EM images of neuronal membranes and segmentation masks from the ISBI segmentation challenge 2012 (more information can be found [here](https://www.frontiersin.org/articles/10.3389/fnana.2015.00142/full?utm_source=Email_to_authors_&utm_medium=Email&utm_content=T1_11.5e1_author&utm_campaign=Email_publication&field=&journalName=Frontiers_in_Neuroanatomy&id=152591)).
However, segmentation masks can also be drawn by hand using drawing tools as those which are available in Fiji/ImageJ, see for example the instructions for [Stardist](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki/Stardist). This is not limited to EM images and could also work e.g. for brightfield images. The masks should be saved in the same 8-bit format as the example masks given in our dataset.

**!! For U-Net example dataset, it seems that the ISBI website is currently broken, so please use the alternative link provided. !!**

When using [this link](https://github.com/zhixuhao/unet) to download the dataset, please follow the steps described below:
1. Download the repository that contains the useful data, by clicking on _Clone or download_ and save as a .zip file.
![][UnetDownload_step1]

2. Once you have the folder downloaded, the data we are interested in are the "train-labels.tif" and "train-volume.tif" stacks.
![][UnetDownload_step2]

3. Load "train-volume.tif" stack into [Fiji](https://imagej.net/Fiji/Downloads) and save the stack as an image sequence. 

![][UnetDownload_step3]
![][UnetDownload_step4]

4. The data will now be saved as individual images into a folder of your choice. Repeat the operation for the "train-labels.tif" stack. You can also set aside some of this data as test dataset.
![][UnetDownload_step5]


## Training U-Net in google colab

To train U-Net in Google Colab:


| Network | Link to example training and test dataset | Direct link to notebook in Colab |
|:-:|:-:|:-:|
| U-Net (2D) | [ISBI challenge][UnetISBILink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/U-net_2D_ZeroCostDL4Mic.ipynb) |
| U-Net (3D) | [EPFL dataset][3DUnetDataset] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/U-Net_3D_ZeroCostDL4Mic.ipynb) |

or:

- Download our <a href="https://github.com/HenriquesLab/ZeroCostDL4Mic/releases">streamlined ZeroCostDL4Mic notebooks</a>
 
- Open Google [Colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true)
- Once the notebook is open, follow the instructions.


[UnetISBILink]: http://brainiac2.mit.edu/isbi_challenge/home
[3DUnetDataset]: https://www.epfl.ch/labs/cvlab/data/data-em/

[UnetDownload_step1]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Unet_download_step1_v1.png
[UnetDownload_step2]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Unet_download_step2_v1.png
[UnetDownload_step3]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Unet_download_step3_v1.png
[UnetDownload_step4]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Unet_download_step4_v1.png
[UnetDownload_step5]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Unet_download_step5_v1.png