# Community partner

ZeroCostDL4Mic is a community partner of the [BioImage Model Zoo][bioimageio] and the [AI4Life consortium][ai4life]. This means that you can consume in the notebooks some of the pre-trained models in the zoo and also export trained models in the BioImage Model Zoo, enabling their deployment in other user-friendly software for image processing.

# Fine-tuning a pre-trained model from the BioImage Model Zoo

Some of the models in the BioImage Model Zoo were trained with notebooks from ZeroCostDL4Mic. Thus, it is possible to load again such models in the corresponding notebook to keep training or fine-tuning them with new data, or to do some transfer learning. Here we show you an example of how to identify such models and use them in the notebooks.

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

## Loading a pre-trained model in the notebook for inference

All ZeroCostDL4Mic have the same structure. To reuse the model during training, one just needs to go to section 3 of the notebook and specify that the model to load is from the BioImage Model Zoo and the ID or nick name of the model (displayed in the model card). 

<img src="https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/notebook_section3.png" align="center" width="500"/>

# Contributing a pre-trained model


  [bioimageio]: https://bioimage.io
  [ai4life]: https://ai4life.eurobioimaging.eu/
  [bioimageio_search]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/bioimageio_search.png
  [model_search_results]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/model_search%20results.png
  [model_card]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/model_card_small.png
  [notebook_section3]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/notebook_section3.png
  [notebook_card]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/notebook_card.png
  [model_notebook_card]: https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/bioimageio/model_notebook_card.png




