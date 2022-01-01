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
# Adding a desktop shortcut

To add a shortcut to your installation of PDGui, first of all create an initial shortcut to the "cmd" command on your desktop.  Right mouse click on the desktop and choose New/Shortcut.  Type "cmd" into the item location box and click on Next.  Change the name of the shortcut to "PDGui" and click on Finish.

There should now be a shortcut labelled "PDGui" which you need to right mouse click on and select "Properties".  Under the Shortcut tab change the target to the following (it is assumed that the conda environment is called pdielec);
```
%windir%\System32\cmd.exe "/K" %USERPROFILE%\miniconda3\Scripts\activate.bat %USERPROFILE%\miniconda3\envs\pdielec && pdgui && exit
```

For the "Run:" option change "Normal window" to "Minimised" 

For the "Start in:" option put "%USERPROFILE" (without the quotation marks)and left click "Apply"

If you want to change the icon associated with the shortcut you can do so by clicking on the "Change icon" button and selecting the icon of your choice.  There is an icon (infrared.ico) distributed with the GitHub installation which you can find in Documents\GitHub\PDielec\docs\_static\Figures.  

Click on "Apply" followed by "OK" to complete the shortcut.

Double clicking on the shortcut should the run a minimised Windows command shell and then shortly after a QT window containing the PDGui application should show.


