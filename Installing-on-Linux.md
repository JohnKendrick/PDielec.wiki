It is recommended that the package be installed using conda and summary of how to do this is given below.

From the Miniconda website (https://docs.conda.io/en/latest/miniconda.html) download the latest copy of miniconda

* Install miniconda by going to your download directory and typing;
```
bash Miniconda3-latest-Linux-x86_64.sh 
```
* Once miniconda is installed, log out and log back in again
* Create an new conda environment in which to install PDielec.  In the following example the environment is called pdielec and Python version 3.9 used.  
```
conda create -n pdielec
conda activate pdielec
conda install -c conda-forge pdielec
```

    6  cd home/pdielec/miniconda3/envs/pdielec/lib
    7  cd /home/pdielec/miniconda3/envs/pdielec/lib
    8  ls libstdc++.so*
    9  mkdir Deleted
   10  mv libstdc++.so* Deleted
   11  pdgui
   12  history
