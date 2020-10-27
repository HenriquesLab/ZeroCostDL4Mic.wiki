# Running notebooks locally

In order to run ZeroCostDL4Mic notebooks locally, it is important to ensure that the correct packages are installed. We recommend creating a new conda environment on your local machine for every notebook that you intend to use and to install the required packages with pip from a requirements file. 

For instance, to create a conda environment to run the 3D U-Net notebook locally follow these steps:

1. Open a notebook in Google Colab from the wiki page and import the required packages 

![](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/step_1_install.png)

2. Add a new code cell within Google Colab and run `!pip freeze > requirements.txt`

![](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/step_3_create_requirements.png)

3. Download `requirements.txt` from the Files tab located in the upper left corner of the Google Colab notebook

![](https://github.com/HenriquesLab/ZeroCostDL4Mic/blob/master/Wiki_files/step_5_files_tab.jpg)

4. To create a new conda environment on your local machine, run `$ conda create -n myzerocostenv python=3.6.9` in the terminal
5. Next, activate your new environment by running `$ conda activate myzerocostenv`
6. To install the necessary packages navigate to the location of `requirements.txt` and run `$ pip install -r requirements.txt` 
7. Let us know if you encounter any issues and enjoy ;)