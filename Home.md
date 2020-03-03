# Zero-Cost Deep learning - What is it?

This [**Google Collab**][1] repository intends to provide an easy toolbox for the training and implementation of common Deep Learning approaches to microscopy imaging.

This project is a collaboration between [**Romain Laine**][3], [**Guillaume Jacquemet**][2] and [**Ricardo Henriques**][4].

![][5]

The set of Colab notebooks currently include the following networks:
* **U-net**: for segmentation of bioimagem, typically from electron microscopy data or bright-field imaging. _Convolutional Networks for Biomedical Image Segmentation_ by Olaf Ronneberger, Philipp Fischer, Thomas Brox ([**arXiv paper**][Unet_link]). This notebook was adapted from [**here**][UnetGithublink].
* **Noise2VOID (2D and 3D)**: for denoising directly from the raw data, unsupervised so no need for paired training dataset for training. _Noise2Void - Learning Denoising from Single Noisy Images_ by Alexander Krull, Tim-Oliver Buchholz, Florian Jug ([**arXiv paper**][N2V_arXivlink]).
Original notebook of Noise2Void can be found [**here**][N2V_github].
* **Stardist**: for segmentation of cell nuclei in fluorescence images, specifically designed to detect round/oval objects. _Star-convex Polyhedra for 3D Object Detection and Segmentation in Microscopy_ by
Martin Weigert, Uwe Schmidt, Robert Haase, Ko Sugawara and Gene Myers. ([**arXiv paper**][Stardist_arxivLink]).
* **Artificial labelling (fnet)**: provides pseudo-fluorescence images from bright-field or EM data. _Label-free prediction of three-dimensional fluorescence images from transmitted light microscopy_ by Chawin Ounkomol, Sharmishtaa Seshamani, Mary M. Maleckar, Forrest Collman & Gregory R. Johnson ([**Nature Methods paper**][fnet_NMethLink]). The code is originally based on the code found [**here**][fnetGithubLink].

# How to get and open the notebooks
The notebooks can be downloaded from [**here**][6], by downloading the entire repository which includes all the notebooks.

![][7]

Then, go to the [**Google colab page**][1] and click _File > Open notebooks... > Upload_ and select the notebook that you are interested in using. 
![][8]

Then, follow the instructions described in the specific notebook that you selected to install the relevant packages, load the training dataset, train, check on test dataset and perform inference on unseen dataset.

 # How to get our test dataset
The test dataset can be downloaded from this [**google drive link**][Gdrive_Link].

  [1]: https://colab.research.google.com/notebooks/intro.ipynb
  [2]: https://twitter.com/guijacquemet
  [3]: https://twitter.com/LaineBioImaging
  [4]: https://twitter.com/HenriquesLab
  [5]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/ColabPaperFigure1_v4.png
  [6]: https://github.com/HenriquesLab/ZeroCostDL4Mic/tree/master/Colab_notebooks
  [7]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/DirectDownloadGithub.png
  [8]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/OpenNotebook.png
  [Gdrive_Link]: https://drive.google.com/drive/folders/1Q_y-Ggrv9N_8_0jX-41LUw4wqEE1a8XY?usp=sharing
  [Unet_link]: https://arxiv.org/abs/1505.04597
  [UnetGithublink]: https://github.com/zhixuhao/unet
  [N2V_arXivlink]: https://arxiv.org/abs/1811.10980
  [N2V_github]: https://github.com/juglab/n2v
  [Stardist_arxivLink]: https://arxiv.org/abs/1806.03535
  [fnet_NMethLink]: https://www.nature.com/articles/s41592-018-0111-2
  [fnetGithubLink]: https://github.com/AllenCellModeling/pytorch_fnet