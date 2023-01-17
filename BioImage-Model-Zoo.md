# Community partner

ZeroCostDL4Mic is a community partner of the [BioImage Model Zoo][bioimageio] and the [AI4Life consortium][ai4life]. This means that in the notebooks, you can consume some of the pre-trained models of the zoo for [fine-tuning with new data, or to do some transfer learning.](#run-a-training-schedule-using-a-pre-trained-model-from-the-bioimage-model-zoo) Also, these notebooks can [export trained models in the BioImage Model Zoo format](#contributing-a-pre-trained-model), enabling their deployment in other user-friendly software for image processing.

Here we will guide you through the steps to perform any of the previous tasks. 

# Find ZeroCostDL4Mic resources in the BioImage Model Zoo
## Search for models compatible with ZeroCostDL4Mic
The easiest way to surf the BioImage Model Zoo webpage is by using the search bar. **Writing `zerocostdl4mic`**, the webpage will show the resources that are related to the ZeroCostDL4Mic platform. One can also click on the logo and get to the same page. 

<img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/bioimageio_search.png" align="center" width="600"/>

All the resources in the zoo are represented by cards. These contain practical and interactive information about the item, which can be models, training data, notebooks or other applications. To look for the models, one can **click on `Models`** after searching for ZeroCostDL4Mic:

<img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/model_search%20results.png" align="center" width="600"/>

### Open the correct notebook
The models trained with ZeroCostDL4Mic notebooks are linked to the corresponding notebook in the platform. To identify which one it is exactly, one can click on the puzzle logo of the model card. The card of the corresponding notebook will pop up and then, one can directly click on `Open colab` or look for that notebook in the platform.

<img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/model_card_small.png" align="left" width="300"/>
<img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/model_notebook_card.png" align="center" width="500"/>


## Search for a pre-trained model compatible with a notebook

One may be interested in a specific notebook or neural network available in the ZeroCostDL4Mic platform and would like to search for existing trained models. That is possible by searching for ZeroCostDL4Mic content with the search bar and clicking on `Applications`. There, all the notebooks can be found. For each notebook's card, one can see the existing pre-trained models in the zoo compatible with this notebook 

<img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/notebook_card.png" align="center" width="500"/>

# Run a training schedule using a pre-trained model from the BioImage Model Zoo

All ZeroCostDL4Mic have the same structure. To reuse the model during training, one can go to section 3 of the notebook and specify that the model is from the BioImage Model Zoo and the ID or nickname of the model (displayed on the model card). 

<img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/notebook_section3.png" align="center" width="700"/>

# Contributing a pre-trained model
After the assessment of the new model's performance, in section 5, it is possible to export the recently trained model following the format of the BioImage Model Zoo. Thus, it can be directly [uploaded to the BioImage Model Zoo](https://bioimage.io/docs/#/contribute_models/README?id=_2-upload-the-model-to-the-bioimage-model-zoo-a-hrefhttpsocembldeindexphpsjbwwjggsxh0vym6-target_blank-relnoopenervideo-tutorial) as a new model.

<img src="https://raw.githubusercontent.com/HenriquesLab/ZeroCostDL4Mic/master/Wiki_files/bioimageio/model_export.png" align="center" width="700"/>

  [bioimageio]: https://bioimage.io
  [ai4life]: https://ai4life.eurobioimaging.eu/
  [bioimageio_search]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/bioimageio_search.png
  [model_search_results]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/model_search%20results.png
  [model_card]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/model_card_small.png
  [notebook_section3]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/notebook_section3.png
  [notebook_card]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/notebook_card.png
  [model_notebook_card]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/model_notebook_card.png




