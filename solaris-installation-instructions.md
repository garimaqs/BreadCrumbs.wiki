```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
***

```
git clone https://github.com/CosmiQ/solaris.git
cd solaris
conda env create -n ra-solaris -f environment.yml 
conda init
exit
```
***
```
conda activate ra-solaris
pip install .
```
***
```
pip install opencv-python-headless
conda install -c conda-forge ipywidgets
```