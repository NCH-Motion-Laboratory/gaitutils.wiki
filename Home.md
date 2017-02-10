# Gaitutils

Gaitutils can be used to extract, process and visualize gait data (raw data, model outputs, EMG data). It supports reading data from Vicon Nexus or directly from c3d files (requires the btk package). Note that it is still under heavy development.

# Installation

First, a Python interpreter is needed. Anaconda is recommended. Due to Nexus/btk compatibility, it's best to get the 32-bit version for Python 2.7. Download from https://www.continuum.io/downloads

If you want to be able to read c3d files directly, you also need to install the btk Python bindings. Download and install from https://pypi.python.org/pypi/btk/0.3 (the Windows i386 version).

Gaitutils itself can be installed by downloading the package (e.g. in zip format) from the main GitHub page. However, the recommended way is to use the git version control system, so you can easily update your local copy. Install e.g. Git for Windows from https://git-scm.com/download/win. Then open up the git Bash shell (from the Windows menu). Inside the shell, change the directory to wherever you want to install (`cd` command) and clone the repository by typing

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

To verify your installation is ok, start up interactive Python (IPython or Spyder IDE). If the installation was successful, you should be able to do:

`import gaitutils`

The first import should create a config file named `.gaitutils.cfg` in your home directory. You can edit the file to reflect your own system settings.


# Overview

The most important classes are `Trial` and `Plotter`. The `Trial` class provides an interface to trial level data and includes methods for gait cycle normalization etc. The `Plotter` object facilitates plotting of gait data via matplotlib.

# Nexus examples

The following examples use the Nexus Python interface. Before starting them, load a processed gait trial in Vicon Nexus (one where recon, label, filter have been run, events marked and Plug-in Gait executed).

## Extract and model data


## Plot Plug-in Gait variables

## Plot EMG data

## Automatically mark events in Nexus












