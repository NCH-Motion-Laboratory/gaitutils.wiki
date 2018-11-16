# Gaitutils

Gaitutils can be used to extract, process and visualize gait data (raw data, model outputs, EMG data). It supports reading data from Vicon Nexus or directly from c3d files (requires the btk package). Note that it is still under heavy development.

# Installation

## Python

Anaconda is the recommended distribution. Either the 32-bit or 64-bit version should work. At this time, only Python 2.7 is supported, due to btk and Nexus being Python 2 only.

Download Anaconda from https://www.continuum.io/downloads and install. Installing as a regular user may make things easier, since then you can install new packages without admin privileges.

It is not necessary (and not recommended) to add Anaconda to system path during installation.

## Configuring conda

Conda supports a feature called environments. Each enviroment can have its own Python version and a set of packages.

Gaitutils comes with a conda enviroment file that allows you to conveniently install all required packages into an environment (except btk). If you want to install the packages manually, see the appendix.


## Creating the conda environment

Open Anaconda Prompt from Windows menu. Change to the gaitutils directory. Give the command

    curl -O https://raw.githubusercontent.com/jjnurminen/gaitutils/master/environment_py27.yml
    conda create -f environment_py27.yml

To activate the environment in Anaconda Prompt, type

    conda activate gaitutils_py2

NOTE: the automatically installed gaitutils package in the environment is currently broken - please see Appendix for install via git

## Activating the environment automatically - Windows shells

TODO

## Activating the environment automatically - bash-style shells

Create a file called `.bashrc` in your home directory. Put the following lines there:

    . /c/Anaconda2/etc/profile.d/conda.sh
    conda activate gaitutils-py2

These commands will activate the gaitutils-py2 enviroment whenever you open git bash. Change `c/Anaconda2` to your Anaconda install directory. `c` is the drive letter.

## Installing btk

If you want to be able to read c3d files directly, you need to install the btk Python bindings. Download and run the installer from https://pypi.python.org/pypi/btk/0.3. Choose either 32- or 64-bit version, according to which Python you installed.

Unfortunately, btk is always installed into the conda root environment. Thus, if you are using the environment feature as suggested above, copy the folder `C:\Anaconda2\Lib\site-packages\btk` into `C:\Anaconda2\envs\gaitutils-py2\Lib\site-packages\btk`

# Verification

To verify your installation is ok, start up interactive Python (IPython or Spyder IDE). If the installation was successful, you should be able to do:

`import gaitutils`

without error messages.

# Overview

The distribution consists of 1) the `gaitutils` Python package and 2) scripts that interact with a running Nexus application. The former is located under the `gaitutils` directory and the latter are under the `gaitutils/nexus_scripts` directory.

The `gaitutils` package can be used like any other package, i.e. interactively from IPython or in your own Python scripts. The scripts are intended to be run from command line (e.g. from the Git Bash shell). They should be in your path after running `setup.py` (runnable from any directory). Alternatively you can create desktop shortcuts for them, or run them from Nexus pipeline.

There is also a GUI for running various operations (see 'Nexus menu' below)

# Package configuration

The first import of the package (see above) should create a config file named `.gaitutils.cfg` in your home directory. You can edit the file to reflect your own system settings. Settings in this file will override the `default.cfg` which comes with the package. 


# Examples

NOTE: work in progress...

The following examples are designed to run in an IPython shell. Using the Spyder IDE that comes with Anaconda is convenient.

## Plot Plug-in Gait variables from Vicon Nexus

For this example, load some data in Nexus. Run at least recon, label and the Plug-in Gait model. Also mark some foot strikes and toeoffs (at least one gait cycle).

Plotting the sagittal knee angle from Nexus:

    import gaitutils

    pl = gaitutils.Plotter()
    pl.open_nexus_trial()
    pl.layout = [['KneeAnglesX']]
    pl.plot_trial(model_cycles='all')

Result:

![](https://user-images.githubusercontent.com/8491321/31130072-07879e82-a85f-11e7-9bf7-aef438a66423.png)

The layout is specified as a list of lists.

## Nexus menu

GUI for various operations can be launched by running `nexus_menu.py`

# Appendix

## Installing required packages manually

If you choose not to use environments, give the following command to install required packages:

    conda install configobj future xlutils

Some dependencies are not available via conda yet and need to be installed via pip. Type:

    pip install dash dash-renderer dash-html-components dash-core-components plotly pypdf2

## Installing gaitutils via git

Gaitutils itself can be installed by downloading the package (e.g. in zip format) from the main GitHub page. However, the recommended way is to use the git version control system, so you can easily update your local copy. Install e.g. Git for Windows from https://git-scm.com/download/win. Open up the git Bash shell (from the Windows menu). Inside the shell, change the directory to wherever you want to install (`cd directory`) and clone the repository by typing

    git clone https://github.com/jjnurminen/gaitutils

If you get a connection error, you may need to set an HTTP proxy first. This can be permanently configured for git by typing:

    git config --global http.proxy http://myproxy.org:8080
    git config --global https.proxy https://myproxy.org:8080

Replace `myproxy.org` and 8080 by whatever proxy/port you are using.

After cloning, you could setup the package for use by running
   
    python setup.py

in the package directory. However due to the to the package still being frequently updated, it's more convenient to use
   
    python setup.py develop

in which case you don't have to reinstall the package after updates. Then to update your local copy, just run

    git pull

in the package directory. This will get the latest changes from the GitHub repository.


