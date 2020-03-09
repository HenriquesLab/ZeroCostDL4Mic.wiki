# Restore images using CARE:

**CARE** is a deep-learning method capable of image restoration from corrupted bio-images. The network allows image denoising and resolution improvement in 2D and 3D images, in a supervised training manner. The function of the network is essentially determined by the set of images provided in the training dataset. For instance, if noisy images are provided as input and high signal-to-noise ratio images are provided as targets, the network will perform denoising.


This page contains information to help you train CARE networks in google colab using your own images.

## Important disclaimer
CARE was described in 2018 by [Weigert *et al.* in Nature Methods](https://www.nature.com/articles/s41592-018-0216-7)

CARE original code and documentation is freely available in [GitHub](https://github.com/csbdeep/csbdeep).

**Please also cite this original papers when training CARE with our notebooks.**

## Data required to train CARE 

To train a CARE network you need matching images of XXXX (see example bellow).
<p align="center">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/CARE_wiki.png" width="500" title="">
</p>

### Sample preparation and image acquisition






## Training CARE in Google Colab

To train CARE in Google Colab:
- Download our <a href="https://github.com/HenriquesLab/ZeroCostDL4Mic/archive/v0.6.zip" download>streamlined ZeroCostDL4Mic notebooks</a>
 
- Open Google [Colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true)
- Upload one of the CARE notebook (2D or 3D).
- Once the notebook is open, follow the instructions.


