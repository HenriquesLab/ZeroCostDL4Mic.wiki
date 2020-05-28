# Segment Nuclei using Stardist:

**Stardist** is a deep-learning method that can be used to segment cell nuclei in 2D (xy) single images or in stacks (xyt). This page contains information to help you train Stardist networks in google colab using your own images.

## Important disclaimer
Stardist was created by the Myers laboratory and you can access the original papers here:
- [Cell Detection with Star-convex Polygons](https://arxiv.org/abs/1806.03535)
- [Star-convex Polyhedra for 3D Object Detection and Segmentation in Microscopy](https://arxiv.org/abs/1908.03636)

**Please also cite these original papers when using Stardist with our notebook.**

## Stardist resources

- Stardist original code and documentation is freely available in [GitHub](https://github.com/mpicbg-csbd/stardist).

- A stardist Q and A is available [here](https://forum.image.sc/t/neubias-academy-home-webinar-introduction-to-nuclei-segmentation-with-stardist-questions-answers/38274).

- A Stardist Webinar: [Introduction to nuclei segmentation with StarDist](https://www.youtube.com/watch?v=Amn_eHRGX5M&t=2840s)

## Data required to train Stardist 

To train a Stardist network you need matching images of nuclei and of corresponding masks (see example bellow).
<p align="center">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Stardist_nuclei_masks.png" width="500" title="Stardist masks">
</p>

### Sample preparation and image acquisition

Nuclei can be stained using your method of choice (for instance using DAPI for fixed samples or SIR-DNA for live samples) and images can be acquired on a wide variety of instruments. 
For instance, for the training dataset provided with our notebook, cells were incubated for 2h with 0.5 µM SiR-DNA (SiR-Hoechst) before being imaged live using a spinning-disk confocal microscope. The spinning-disk confocal microscope used was a Marianas spinning disk imaging system with a Yokogawa CSU-W1 scanning unit on an inverted
Zeiss Axio Observer Z1 microscope (Intelligent Imaging Innovations, Inc.) equiped with a 20× (NA 0.8) air, Plan Apochromat objective (Zeiss).

### Generating masks for Stardist 2D

Masks can be generated manually in Fiji by following the instructions bellow:
- Install [Fiji](https://fiji.sc/) 
- Install the [LOCI plugin](https://loci.wisc.edu/software/fiji-plugins)  
- Open your Nuclei image in Fiji
- Draw the outlines of the nuclei, one by one, using the freehands selection tool
- Add each outline to the ROI manager (key shortcut "t")
- Once all the nuclei have been outlined, use the LOCI plugin to create a ROI map (Plugins-> LOCI-> ROI map)
- Save the mask image
- Rename the mask image so that it's name matches the corresponding nuclei image


## Training Stardist in google colab

To train Stardist (2D or 3D) in google colab:

| Network | Link to example training and test dataset | Direct link to notebook in Colab |
|:-:|:-:|:-:|
| Stardist (2D) | [here][StardistZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Stardist_2D_ZeroCostDL4Mic.ipynb)|
| Stardist (3D) | [from Stardist github][Stardist3Dgithub] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks/Stardist_3D_ZeroCostDL4Mic.ipynb) |
| Stardist (2D) Fiji version | [here][StardistZenodoLink] | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriquesLab/ZeroCostDL4Mic/blob/master/Colab_notebooks_Beta/Stardist_2D_Fiji_ZeroCostDL4Mic.ipynb)|

or:

- Download our <a href="https://github.com/HenriquesLab/ZeroCostDL4Mic/releases">streamlined ZeroCostDL4Mic notebooks</a>

  
- Open google [colab](https://colab.research.google.com/notebooks/intro.ipynb#recent=true)
- Once the notebook is open, follow the instructions.

[StardistZenodoLink]: https://zenodo.org/record/3715492#.XnMhuXUzY5l
[Stardist3Dgithub]: https://github.com/mpicbg-csbd/stardist/releases/download/0.3.0/demo3D.zip