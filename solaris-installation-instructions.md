## Prerequisite: Miniconda

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
***
## Installing Solaris

**STEP 1: Clone solaris repo from github**
```
git clone https://github.com/CosmiQ/solaris.git
```
**STEP 2: Create conda environment using the yml in the solaris repo**
```
cd solaris
conda env create -n solaris -f environment.yml 
conda init
exit
```

**STEP 3: Activate the solaris environment and install all requirements**
```
cd solaris
conda activate solaris
pip install .
```
**STEP 4: Install some problematic and/or missing packages separately**
```
pip install opencv-python-headless
conda install -c conda-forge ipywidgets
conda install scikit-learn
```