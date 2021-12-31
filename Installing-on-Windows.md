The following instructions should not require admin access to your PC.

# Install Miniconda 

It is recommended that the package be installed using conda and summary of how to do this is given below.

From the Miniconda website (https://docs.conda.io/en/latest/miniconda.html) download the latest copy of miniconda for Windows and install it.
The installation can be installed for the user only (select "Just Me")
* Accept the default folder for installation
* Complete installation ticking only the second of the advanced option boxes
* Check that there is a functioning anaconda shell prompt by typing 'anaconda' in the start menu prompt

# Install PDielec from conda-forge

Once miniconda is installed, open an anaconda shell and create an new conda environment in which to install PDielec.  In the following example the environment is called pdielec.  

```
conda create -n pdielec
conda activate pdielec
conda install -c conda-forge pdielec
```

Test the installation was successful by running pdgui

```
pdgui
```
# Install the Examples from GitHub

To gain access to some examples install the complete package from GitHub and change directory to one of the examples.  There you can run a script to check the program is working properly.  To clone a copy of PDGui first of all install GitHub Desktop from [here](https://desktop.github.com/).  You will need to have a GitHub userid to use the Desktop.  Once GitHub Desktop is installed use your web browser to access PDielec on [GitHub](https://github.com/JohnKendrick/PDielec).  If you go to the "Code" button there should be an option to "Open with GitHub Desktop", select this and the GitHub Desktop program should prompt you to clone PDielec to a local directory Documents\GitHub\PDielec in your user area.

To run an example open an anaconda shell from the start menu and type the following commands;

```
conda activate pdielec
cd Documents\Github\PDielec\Examples\Castep\Na2SO42
pdgui -script script.py
```
