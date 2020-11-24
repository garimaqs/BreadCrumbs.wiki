## Install Miniconda on MacOS
`brew cask install miniconda`

OR <br> 

```
brew install wget 
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
bash Miniconda3-latest-MacOSX-x86_64.sh
```
(replace the link with the appropriate version for your machine from [here](https://docs.conda.io/en/latest/miniconda.html))<br> 
Follow the command-line prompts after running the above. 
## Initiate conda environment from .yml
```
cd dir_containing_yml_file
conda env create -n environment-name -f environment.yml
conda init 
exit
```
Restart the terminal. <br> 
Check if the environment installed properly by running `conda env list`. The environment-name should be on the list. 
Now you can activate the environment
```
conda activate environment-name
```
NOTE: Conda is currently having some issues with creating and removing environments with python 3.8, you might see this error `UserWarning: resource_tracker: There appear to be 1 leaked semaphore objects to clean up at shutdown `. This error is currently unresolved,you can read more about the error [here](https://github.com/conda/conda/issues/9589).

## Delete a conda environment
```
conda env remove --n <environment name> 
```
or to remove all environments
```
conda env remove 
