# Install Miniconda 

It is recommended that the package be installed using conda and summary of how to do this is given below.

From the Miniconda website (https://docs.conda.io/en/latest/miniconda.html) download the latest copy of miniconda

Install miniconda by going to your download directory and typing;

```
bash Miniconda3-latest-Linux-x86_64.sh 
```

Once miniconda is installed, log out and log back in again

# Create a new conda environment and install PDielec

Create an new conda environment in which to install PDielec.  In the following example the environment is called pdielec and Python version 3.9 used.  

```
conda create -n pdielec
conda activate pdielec
conda install -c conda-forge pdielec
```

Test the installation was succesful by running pdgui

```
pdgui
```
# Install the Examples

To gain access to some examples install the complete package from GitHub and change directory to one of the examples.  There you can run a script to check the program is working properly.

```
git clone https://github.com/JohnKendrick/PDielec.git
cd PDielec/Examples/Castep/MgO
pdui -script script.py
```
## Known problems
### OpenGL
Sometimes after an installation the following error message is seen
```
libGL error: MESA-LOADER: failed to open iris: /home/pdielec/miniconda3/envs/pdielec/lib/python3.9/site-packages/PyQt5/../../../libstdc++.so.6: version `GLIBCXX_3.4.29' not found (required by /usr/lib/dri/iris_dri.so) (search paths /usr/lib/dri, suffix _dri)
libGL error: failed to load driver: iris
libGL error: MESA-LOADER: failed to open iris: /home/pdielec/miniconda3/envs/pdielec/lib/python3.9/site-packages/PyQt5/../../../libstdc++.so.6: version `GLIBCXX_3.4.29' not found (required by /usr/lib/dri/iris_dri.so) (search paths /usr/lib/dri, suffix _dri)
libGL error: failed to load driver: iris
libGL error: MESA-LOADER: failed to open swrast: /home/pdielec/miniconda3/envs/pdielec/lib/python3.9/site-packages/PyQt5/../../../libstdc++.so.6: version `GLIBCXX_3.4.29' not found (required by /usr/lib/dri/swrast_dri.so) (search paths /usr/lib/dri, suffix _dri)
libGL error: failed to load driver: swrast
QOpenGLWidget: Failed to create context
```
This occurs because there is a conflict between the stdc++ library installed by the operating system and the one installed by conda.  A simple work-around is to remove the libraries from the conda installation.  Using the error message we can see the directory containing the offending libraries is /home/pdielec/miniconda3/envs/pdielec/lib.  To remove them do the following;
```
cd /home/pdielec/miniconda3/envs/pdielec/lib
ls libstdc++.so*
mkdir Deleted
mv libstdc++.so* Deleted
```
### Python 3.1 problem
Sometimes when installing into an environment containing a pre-existing Python 3.10, the conda installation complains that it can't install because it needs Python 3.1.  It is not clear what the origin of this problem is but a work-around is to downgrade the Python version to 3.9.  