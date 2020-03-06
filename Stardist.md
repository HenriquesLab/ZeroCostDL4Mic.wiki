# Segment Nuclei using Stardist:

**Stardist** is deep-learning method that can be used to segment cell nuclei in 2D (xy) single images or in stacks (xyt). This page contains information to help you train Stardist networks in google colab using your own images.

## Important disclaimer
Stardist was created by the Myers laboratory and you can access the original papers here:
- [Cell Detection with Star-convex Polygons](https://arxiv.org/abs/1806.03535)
- [Star-convex Polyhedra for 3D Object Detection and Segmentation in Microscopy](https://arxiv.org/abs/1908.03636)

Stardist original code and documentation is freely available in [GitHub](https://github.com/mpicbg-csbd/stardist).

**Please also cite these original papers when using Stardist with our notebook.**

## Data required to train Stardist 

To train a Stardist network you need matching images of nuclei and of corresponding masks (see example bellow).
<p align="center">
  <img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Stardist_nuclei_masks.png" width="500" title="Stardist masks">
</p>

### Sample preparation and image acquisition

Nuclei can be stained using your method of choice (for instance using DAPI for fixed samples or SIR-DNA for live samples) and images can be acquired on a wide variety of instruments. 
For instance, for the training datasets provided, cells were incubated with ..... (protocol here) and imaged live using a spining disk confocal microscope (more details...)

### Generating masks

Masks can be generated manually in Fiji / imageJ by following the instructions bellow:
- Install [Fiji](https://fiji.sc/) 
- Install the [LOCI plugin](https://loci.wisc.edu/software/fiji-plugins)  
- Open your Nuclei image in Fiji
- Draw the outlines of the nuclei, one by one, using the freehands selection tool
- Add each outline to the ROI manager (key shortcut "t")
- Once all the nuclei have been outlined, create a new image that has the same dimension as your nuclei image (File-> New-> Image)
- Select your new image 
- Select all the ROI from the ROI manager and fill them (Edit-> Fill)
- Use the LOCI plugin to create a ROI map (Plugins-> LOCI-> ROI map)
- Save the image



## Training Stardist in google colab

To open Stardist in google colab 
Once the notebook is open, follow the instructions.


