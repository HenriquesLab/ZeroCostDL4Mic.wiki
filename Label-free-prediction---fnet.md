# Label-prediction using fnet:

**fnet** is a deep-learning method that can be used to predict fluorescent labels from brightfield data. This page contains information to help you train Fnet networks in google colab using your own images.

## Important disclaimer
Fnet was created by the Johnson laboratory at the Allen Institute and you can access the original paper here:
- [Label-free prediction of three-dimensional fluorescence images from transmitted-light microscopy](https://www.nature.com/articles/s41592-018-0111-2)

fnet code and documentation from the original publication (used here) is freely available in [GitHub](https://github.com/AllenCellModeling/pytorch_fnet/tree/release_1).

**Please also cite these original papers when using fnet with our notebook.**

## Data required to train fnet 

To train an Fnet network you need matching images of cells in a bright-field and in a fluorescent channel (see example below).
<p align="center">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Fnet -wiki.png" width="500" title="Fnet training data example">
</p>

### Sample preparation and image acquisition

Training fnet in the provided colab notebook requires 3D stacks in two channels, e.g. brightfield and fluorescent which can be acquired for example on confocal microscopes.
To prepare a training set, the stacks need to be split into individual folders by channel. The signal files (brightfield) and their respective targets (fluorescence) must be in the same order in their respective folders. It is therefore advisable to number source-target pairs or to give the files the same names.

## Training fnet in google colab

| Network | Link to example training and test dataset | Direct link to notebook in Colab |
|:-:|:-:|:-:|
| Label-free prediction (fnet) | [here][fnetZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/fnet_ZeroCostDL4Mic.ipynb) |

or:

To train fnet in Google Colab:
- Download our <a href="https://github.com/HenriquesLab/ZeroCostDL4Mic/releases">streamlined ZeroCostDL4Mic notebooks</a>
 
- Open Google [Colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true)
- Upload the fnet notebook.
- Once the notebook is open, follow the instructions.

[fnetZenodoLink]: https://zenodo.org/record/3713386#.XnEJbC2cZQI
