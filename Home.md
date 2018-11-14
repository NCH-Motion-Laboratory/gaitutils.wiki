NOTE: these docs are seriously work in progress, especially the examples!

# Gaitutils

Gaitutils can be used to extract, process and visualize gait data (raw data, model outputs, EMG data). It supports reading data from Vicon Nexus or directly from c3d files (requires the btk package). Note that it is still under heavy development.

# Installation

Gaitutils requires a Python interpreter and some supporting libraries. If you don't have Python on your system, it needs to be installed first.

## Python and additional libraries

Anaconda is the recommended Python environment. Either the 32-bit or 64-bit version should work. At this time, only Python 2.7 is supported, mostly due to btk and Nexus being Python 2 compatible only.

Download from https://www.continuum.io/downloads and install. Installing as a regular user may also make things easier, since then you can install new packages without admin privileges.

Next, install some additional packages that are not included with Anaconda. Open the Anaconda Prompt (search in Windows menu) and type:

    conda install configobj future xlutils

Some dependencies are not available via conda yet and need to be installed via pip. Type:

    pip install dash dash-renderer dash-html-components dash-core-components plotly pypdf2

If you want to be able to read c3d files directly, you also need to install the btk Python bindings. Download and run the installer from https://pypi.python.org/pypi/btk/0.3. Choose either 32- or 64-bit version, according to which Python you installed.

## Version control and package installation

Gaitutils itself can be installed by downloading the package (e.g. in zip format) from the main GitHub page. However, the recommended way is to use the git version control system, so you can easily update your local copy. Install e.g. Git for Windows from https://git-scm.com/download/win. Then open up the git Bash shell (from the Windows menu). Inside the shell, change the directory to wherever you want to install (`cd` command) and clone the repository by typing

    git clone https://github.com/jjnurminen/gaitutils

If you get a connection error, you may need to set an HTTP proxy first. This can be permanently configured for git by typing:

    git config --global http.proxy http://myproxy.org:8080
    git config --global https.proxy https://myproxy.org:8080

Replace `myproxy.org` and 8080 by whatever proxy/port you are using.


## Making Anaconda work in the git bash shell

By default, Anaconda will not work in git bash, since it does not add itself to system path. Create a file called `.bashrc` in your home directory. Put the following lines there:

    . /c/Anaconda/etc/profile.d/conda.sh
    conda activate

Change `c/Anaconda/` to your Anaconda install directory. `c` is the drive letter.

## Set up and testing

After cloning, you could setup the package for use by running
   
    python setup.py

in the package directory. However due to the to the package still being frequently updated, it's more convenient to use
   
    python setup.py develop

in which case you don't have to reinstall the package after updates. Then to update your local copy, just run

    git pull

in the package directory. This will get the latest changes from the GitHub repository.

To verify your installation is ok, start up interactive Python (IPython or Spyder IDE). If the installation was successful, you should be able to do:

`import gaitutils`


## Windows file associations

By default, Anaconda does not associate the Python interpreter with Python files, so you cannot run them from Windows Explorer. If you want to create Desktop shortcuts for Python scripts, it may be useful to set the association.


# Overview

The distribution consists of 1) the `gaitutils` Python package and 2) scripts that interact with a running Nexus application. The former is located under the `gaitutils` directory and the latter are under the `nexus_scripts` directory.

The `gaitutils` package can be used like any other package, i.e. interactively from IPython or in your own Python scripts. The scripts are intended to be run from command line (e.g. from the Git Bash shell). Alternatively you can create desktop shortcuts for them, or run them from Nexus pipeline.

There is also a GUI for running various operations (see 'Nexus menu' below)

# Customizing for your setup

The first import of the package (see above) should create a config file named `.gaitutils.cfg` in your home directory. You can edit the file to reflect your own system settings. Settings in this file will override the `default.cfg` which comes with the package. 


# Examples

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

## Plot EMG data

## Processing tools




## Nexus menu

Open a shell and type `nexus_menu.py`. You should see a menu resembling the following: 

![](https://user-images.githubusercontent.com/8491321/31129229-9a64cec6-a85c-11e7-8635-d672d10f834d.png)

Various Nexus-related tasks can be performed from the menu.
 











