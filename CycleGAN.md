# Unpaired image-to-image translation using CycleGAN

CycleGAN is a method that can capture the characteristics of one image domain and figure out how these characteristics could be translated into another image domain, all in the absence of any paired training examples (ie transform a horse into zebra or apples into oranges). While CycleGAN can potentially be used for any type of image-to-image translation, we illustrate that it can be used to predict what a fluorescent label would look like when imaged using another imaging modalities.

## Important disclaimer

Our cycleGAN notebook is based on the following paper: 

- [Unpaired Image-to-Image Translation using Cycle-Consistent Adversarial Networks](https://arxiv.org/abs/1703.10593)

<font size = 4>The source code of the CycleGAN PyTorch implementation  can be found in: https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix

<font size = 4>**Please also cite this original paper when using or developing our notebook.**


## Data required to train CycleGAN 

To train CycleGAN, **you only need two folders containing PNG images**. The images do not need to be paired. The provided training dataset is already split in two folders called Training_source and Training_target. 

<img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/unpaired-image_translation.png" width="400" height="400" border="0">

 - While you do not need paired images to train CycleGAN, if possible, **we strongly recommend that you generate a paired dataset. This means that the same image needs to be acquired in the two conditions. These images can be used to assess the quality of your trained model (Quality control dataset)**. The quality control assessment can be done directly in the notebook.

 - Please note that you currently can **only use .PNG files!**

### Sample preparation and image acquisition


Coming soon...


## Training CycleGAN in Google Colab

| Network | Link to example training and test dataset | Direct link to notebook in Colab |
|:-:|:-:|:-:|
| CycleGAN | [here](https://zenodo.org/record/3941884#.XxrmkGMzaV4) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks_Beta/CycleGAN_ZeroCostDL4Mic.ipynb) 

or:

To train CycleGAN in Google Colab:
- Download our <a href="https://github.com/HenriquesLab/ZeroCostDL4Mic/releases">streamlined ZeroCostDL4Mic notebooks</a>
 
- Open Google [Colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true)
- Once the notebook is open, follow the instructions.


