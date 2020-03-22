This page collects all tips and tricks that we discovered by testing and troubleshooting the notebooks and networks. This is a really useful section to have a read through if you encounter any issues!
Also, please feel free to let us know if you find any other tips and tricks or if you have any questions !

# Tips and tricks

* The patch sizes of Label-free prediction (fnet) are hard-coded within the network itself. Currently the patches are 64x64x32 (x,y,z). So, the dataset used for training need to be at the very minimum these sizes, otherwise the notebook will crash.

# FAQs

* **Where can I find my Google Drive's content on the notebooks?**
The Google Drive containing the data should be first mounted. There is always a dedicated cell for that in each of the notebook (see section 1.2 on the Stardist notebook for instance). Once mounted, the dataset will be accessible on the left of the notebook page in the _Files_ tab, _gdrive/My Drive_. 
So, run the cell (**1**), check that the drive is mounted properly (**2**) and access your data on the left using the _Files_ tab (**3**).

![][GDriveContentAccess]


[GDriveContentAccess]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/GDriveAccess_v2.png

