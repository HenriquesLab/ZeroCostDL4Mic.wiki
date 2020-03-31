This page describes the workflow of a typical notebook run-through in a step-by-step fashion. You can also refer to [this video](https://www.youtube.com/watch?v=GzD2gamVNHI&feature=youtu.be) for a complete run-through.

But here are the different steps:

1. Decide what task you want to perform using ZeroCostDL4Mic: we currently provide published networks that can perform **image segmentation**, **denoising**, **restoration** and **artificial labelling**. Please refer to [our main Wiki page](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki) for info on the currently implemented notebooks. You should also read our [bioRxiv preprint](https://www.biorxiv.org/content/10.1101/2020.03.20.000133v1) on the general framework to understand whether that's the right tool for you.
![][NetworkTasksFigure]

2. Now, you need some training dataset. You can either test the networks on the example training dataset that we provide or generate your own training dataset to be used on your own data. The different pages of our Wiki describe how to acquire the data you need in order to train the different networks. 

If you decide to simply test the networks on our example training dataset, you can simply follow the different Zenodo links that we provide on [our main Wiki page](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki). You can download the whole dataset by clocking on the **Download** button on the Zenodo pages. (For U-net we do not provide dataset ourselves but point towards an available dataset originally generated for the ISBI 2012 Segmentation challenge, see the [U-net page](https://github.com/HenriquesLab/ZeroCostDL4Mic/wiki/Unet) for details).

3. You can directly open the Google Colab notebook from our [main Wiki page], by clocking on the corresponding **Open In Colab badge** ![][ColabBadge]. This will automatically Open 




[NetworkTasksFigure]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/Representative_dataset.png
[ColabBadge]: https://colab.research.google.com/assets/colab-badge.svg