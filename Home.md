# ZeroCostDL4Mic - What is it?

## Overview

ZeroCostDL4Mic is a toolbox for the training and implementation of common Deep Learning approaches to microscopy imaging. It exploits the ease-of-use and access to GPU provided by [**Google Colab**][1]. 

![][WikiMainFigure]

## Currently implemented networks

![][NetworkTasksFigure]

We currently provide Colab notebooks for the following popular networks:
* **U-net**: for segmentation of bioimages, typically from electron microscopy data or bright-field imaging. This notebook was adapted from [**here**][Unet_Github_link]. **References**: _Convolutional Networks for Biomedical Image Segmentation_ by Olaf Ronneberger, Philipp Fischer, Thomas Brox ([**arXiv**][Unet_arXiv_link]) and _U-Net: deep learning for cell counting, detection, and morphometry_ by Thorsten Falk, Dominic Mai, Robert Bensch et al. ([**Nature Methods**][Unet_NMeth_link]). 

* **Noise2Void (2D and 3D)**: for denoising directly from the raw data, unsupervised so no need for paired training dataset for training. Original notebook of Noise2Void can be found [**here**][N2V_Github_link]. **References**: _Noise2Void - Learning Denoising from Single Noisy Images_ by Alexander Krull, Tim-Oliver Buchholz, Florian Jug ([**arXiv paper**][N2V_arXiv_link]).

* **Stardist**: for segmentation of cell nuclei in fluorescence images, specifically designed to detect round/oval objects. This notebook was adapted from [**here**][Stardist_Github_link]. **References**: _Cell Detection with Star-convex Polygons_ by Uwe Schmidt, Martin Weigert, Coleman Broaddus, and Gene Myers ([**arXiv paper**][Stardist_arXiv_link1]) and _Star-convex Polyhedra for 3D Object Detection and Segmentation in Microscopy_ by Martin Weigert, Uwe Schmidt, Robert Haase, Ko Sugawara and Gene Myers ([**arXiv paper**][Stardist_arXiv_link2]). 

* **Label-free prediction (fnet)**: provides pseudo-fluorescence images from bright-field or EM data. The code is originally based on the code found [**here**][fnet_Github_link]. **References**: _Label-free prediction of three-dimensional fluorescence images from transmitted light microscopy_ by Chawin Ounkomol, Sharmishtaa Seshamani, Mary M. Maleckar, Forrest Collman & Gregory R. Johnson ([**Nature Methods paper**][fnet_NMeth_link]). 

* **CARE (2D and 3D)**: provides image restoration (denoising and resolution enhancement, among other features) using fully supervised training. The notebook was adapted from [**here**][CARE_Github_link]. **References**: _Content-aware image restoration: pushing the limits of fluorescence microscopy_ by Martin Weight et al. ([**Nature methods paper**][CARE_NatMethods_link]).

## Want to see a short video demonstration?

| Description of the ZeroCostDL4Mic notebooks | Running a ZeroCostDL4Mic notebook | Example data in ZeroCostDL4Mic |
|:-:|:-:|:-:|
| [![](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/SuppVideo1_Screenshot_DescriptionOfNotebook.png)](https://youtu.be/PUuQfP5SsqM) | [![](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Screenshot_RunningAZeroCostDL4MicNotebook.png)](https://youtu.be/a0EIX1hx_F8) | [![](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Screenshot_AnalysisOfExampleDataInZeroCostDL4Mic.png)](https://youtu.be/lC_d4xGYvi4) |

# How to get the notebooks?
If you want to get the latest stable release of the all the notebooks as a set of individual files, it can be downloaded from [**here**][6]. All the notebooks are included in the compressed folder.

![][7]

Alternatively it is possible to open the current versions of individual notebooks directly from GitHub into Cola by clicking one of the links below. You will need to create a local copy to your Google Drive in order to save and modify the notebooks.

| Network | Task | Direct link to notebook in Colab |
|:-:|:-:|:-:|
|U-net | Segmentation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/U-net_ZeroCostDL4Mic.ipynb) |
| Stardist  | Nuclei segmentation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Stardist_ZeroCostDL4Mic.ipynb) |
| Noise2Void (2D) | Denoising | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Noise2VOID_2D_ZeroCostDL4Mic.ipynb) |
| Noise2Void (3D) | Denoising | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Noise2VOID_3D_ZeroCostDL4Mic.ipynb) |
| CARE (2D) | Denoising | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/CARE_2D_ZeroCostDL4Mic.ipynb) |
| CARE (3D) | Denoising | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/CARE_3D_ZeroCostDL4Mic.ipynb) |
| Label-free prediction (fnet) | Artificial labelling | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/fnet_ZeroCostDL4Mic.ipynb) |



 # How to get the training and test datasets?

The figure below shows some of the representative dataset that we provide as test dataset. The description on how to acquire similar test dataset is described in the pages shown in the side bar of this page, as well as on our Supplementary Information. 

![][TrainingDataFigure]

With the exception of the U-net training data, the training and test datasets were generated by our labs and can be downloaded from Zenodo using the various links below. The U-net data was obtained from the ISBI segmentation contest.

| Network | Task | Link to example training and test dataset |
|:-:|:-:|:-:|
|U-net | Segmentation | [ISBI segmentation challenge][UnetISBILink]|
| Stardist  | Nuclei segmentation |[here][StardistZenodoLink]|
| Noise2Void (2D) | Denoising |[here][Noise2Void2DZenodoLink]|
| Noise2Void (3D) | Denoising |[here][Noise2Void3DZenodoLink]|
| CARE (2D) | Denoising |[here][CARE2DZenodoLink]|
| CARE (3D) | Denoising |[here][CARE3DZenodoLink]|
| Label-free prediction (fnet) | Artificial labelling |[here][fnetZenodoLink]|


 # How to open the notebooks?
Then, go to the [**Google colab page**][1] and click _File > Open notebooks... > Upload_ and select the notebook that you are interested in using. 
![][8]

Then, follow the instructions described in the specific notebook that you selected to install the relevant packages, load the training dataset, train, check on test dataset and perform inference on unseen dataset.

# Collaborators
To be added...


  [1]: https://colab.research.google.com/notebooks/intro.ipynb
  [2]: https://twitter.com/guijacquemet
  [3]: https://twitter.com/LaineBioImaging
  [4]: https://twitter.com/HenriquesLab
  [5]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/ColabPaperFigure1_v4.png

  [WikiMainFigure]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/MainFig1_Wiki_v11.png
  [TrainingDataFigure]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/TrainingDataset_ShowOff_v3.png

  [Unet_arXiv_link]: https://arxiv.org/abs/1505.04597
  [Unet_Github_link]: https://github.com/zhixuhao/unet
  [Unet_NMeth_link]: https://www.nature.com/articles/s41592-018-0261-2#author-information
  [N2V_arXiv_link]: https://arxiv.org/abs/1811.10980
  [N2V_Github_link]: https://github.com/juglab/n2v
  [Stardist_arxiv_link1]: https://arxiv.org/abs/1806.03535
  [Stardist_arxiv_link2]: http://openaccess.thecvf.com/content_WACV_2020/papers/Weigert_Star-convex_Polyhedra_for_3D_Object_Detection_and_Segmentation_in_Microscopy_WACV_2020_paper.pdf
  [Stardist_Github_link]: https://github.com/mpicbg-csbd/stardist
  [fnet_NMeth_link]: https://www.nature.com/articles/s41592-018-0111-2
  [fnet_Github_link]: https://github.com/AllenCellModeling/pytorch_fnet
  [CARE_NatMethods_link]: https://www.nature.com/articles/s41592-018-0216-7
  [CARE_Github_link]: https://github.com/csbdeep/csbdeep

  [6]: https://github.com/HenriquesLab/ZeroCostDL4Mic/releases
  [7]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/DirectDownloadGithub_Release.png
  [8]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/OpenNotebook.png

  [TrainingData_Link]: https://drive.google.com/drive/folders/1Q_y-Ggrv9N_8_0jX-41LUw4wqEE1a8XY?usp=sharing
  [NetworkTasksFigure]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Representative_dataset.png

  [StardistZenodoLink]: https://zenodo.org/record/3713307#.XnECAS2cZQI
  [Noise2Void2DZenodoLink]: https://zenodo.org/record/3713315#.XnEC6i2cZQI
  [Noise2Void3DZenodoLink]: https://zenodo.org/record/3713326#.XnEJjy2cZQI
  [CARE2DZenodoLink]: https://zenodo.org/record/3713330#.XnEJoi2cZQI
  [CARE3DZenodoLink]: https://zenodo.org/record/3713337#.XnEJui2cZQI
  [fnetZenodoLink]: https://zenodo.org/record/3713386#.XnEJbC2cZQI
  [UnetISBILink]: http://brainiac2.mit.edu/isbi_challenge/home

  
  [SeamusTwitterHandle]: https://twitter.com/seamus_holden

