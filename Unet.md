# U-net:

**U-net** is an encoder-decoder architecture originally used for image segmentation. The first half of the U-net architecture is a downsampling convolutional neural network which acts as a feature extractor from input images. The other half upsamples these results and restores an image by combining results from downsampling with the upsampled images.

## Important disclaimer
U-net was described in the following papers:

- [**U-Net: Convolutional Networks for Biomedical Image Segmentation** by *Olaf Ronneberger, Philipp Fischer and Thomas Brox*](https://arxiv.org/abs/1505.04597)
- [**U-Net: deep learning for cell counting, detection, and morphometry** by *Thorsten Falk et al.*](https://www.nature.com/articles/s41592-018-0261-2)

U-net original code and documentation is freely available in [github](https://github.com/zhixuhao/unet) 

**Please also cite these original papers when using U-net with our notebook.**

## Data required to train U-net 

To train an U-net network you need matching images of input (8-bit TIF) and masks (8-bit TIF). Additionally, the masks within the training dataset should have values being either **0** or **255**.

<p align="center">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/wiki unet.png" width="500" title="U-net training data example">
</p>

### Sample preparation and image acquisition

More information soon


## Training U-net in google colab

To train U-net in Google Colab:


| Network | Link to example training and test dataset | Direct link to notebook in Colab |
|:-:|:-:|:-:|
| U-net | [ISBI challenge][UnetISBILink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/U-net_ZeroCostDL4Mic.ipynb) |

or:

- Download our <a href="https://github.com/HenriquesLab/ZeroCostDL4Mic/releases">streamlined ZeroCostDL4Mic notebooks</a>
 
- Open Google [Colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true)
- Once the notebook is open, follow the instructions.


 [UnetISBILink]: http://brainiac2.mit.edu/isbi_challenge/home
