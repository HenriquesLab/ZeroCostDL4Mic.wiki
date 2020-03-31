This page describes the workflow of a typical notebook run-through in a step-by-step fashion. You can also refer to [this video](https://www.youtube.com/watch?v=GzD2gamVNHI&feature=youtu.be) for a complete run-through.

But here are the different steps:

1. Decide what task you want to perform using ZeroCostDL4Mic: we currently provide published networks that can perform **image segmentation**, **denoising**, **restoration** and **artificial labelling**. Please refer to [our main Wiki page](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki) for info on the currently implemented notebooks. You should also read our [bioRxiv preprint](https://www.biorxiv.org/content/10.1101/2020.03.20.000133v1) on the general framework to understand whether that's the right tool for you.
![][NetworkTasksFigure]

2. Now, you need some training dataset. You can either test the networks on the example training dataset that we provide or generate your own training dataset to be used on your own data. The different pages of our Wiki describe how to acquire the data you need in order to train the different networks. 

If you decide to simply test the networks on our example training dataset, you can simply follow the different Zenodo links that we provide on [our main Wiki page](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki). You can download the whole dataset by clocking on the **Download** button on the Zenodo pages. (For U-net we do not provide dataset ourselves but point towards an available dataset originally generated for the ISBI 2012 Segmentation challenge, see the [U-net page](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki/Unet) for details).

FIGURE ZENODO

3. In order for Google Colab to have access to these data, they need to be uploaded to your Google Drive. you can do that simply by logging into your Google Drive account and clicking on NEWFIFURE and then use the _Folder upload_ option.

FIGURE UPLOAD FOLDER GDRIVE

4. You can directly open the Google Colab notebook from our [main Wiki page], by clicking on the corresponding **Open In Colab badge** ![][ColabBadge]. This will automatically open the notebook on Google Colab. 

FIGURE OPENINCOLAB

On the left-hand side you will find a Table of content that can be navigated through by clocking on the different items. It is important that you read the **0. Before getting started** section.

FIGURE TOC

At that stage, you will not be bale to make changes to the notebook unless you save a copy of the notebook. This can be easily done by going into _File_ and _Save a copy in Drive..._. If you are signed into a Google Drive account, this will automatically save a copy of the notebook in your Google Drive in the **Colab Notebooks** folder.

FIGURE COLABNOTEBOOK FOLDER in GDRIVE

5. Now you're in the notebook, the first step is to check whether Google Colab will currently allow GPU access and, if so, what type. You can do this by running the **1.1 Change the run-time** section. The GPU type is described on the last line of the Cell output. Here, we have been allocated _Tesla P100-PCIE-16GB_.

FIGURE GPU ACCESS

6. Then, you need to give Google Colab access to the data that you uploaded into your Google Drive. This step is called **Mounting the drive** and is executed in the **1.2 Mount your Google Drive** section. You will need to be logged in and provide an access code accessible via the provided link in the notebook.

FIGURE MOUNTING THE DrIVE


[NetworkTasksFigure]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Representative_dataset.png
[ColabBadge]: https://colab.research.google.com/assets/colab-badge.svg