This page collects all tips and tricks that we discovered by testing and troubleshooting the notebooks and networks. This is a really useful section to have a read through if you encounter any issues!
Also, please feel free to let us know if you find any other tips and tricks or if you have any questions !

# Tips and tricks

* The patch sizes of Label-free prediction (fnet) are hard-coded within the network itself. Currently the patches are 64x64x32 (x,y,z). So, the dataset used for training need to be at the very minimum these sizes, otherwise the notebook will crash.

# FAQs

* **Why does my notebook crash?** 
