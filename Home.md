# Gaitutils

Gaitutils can be used to extract, process and visualize gait data (raw data, model outputs, EMG data). It supports reading data from Vicon Nexus or directly from c3d files (requires the btk package). Note that it is still under heavy development.

# Installation

## Python

[Anaconda](https://www.anaconda.com/download/) is the recommended distribution. You can install either 32-bit or 64-bit version. The Python version does not matter either. The correct Python version is automatically installed via the environment (see below).

## Installation via environment file

Conda supports a feature called environments. Each enviroment can have its own Python version and a set of packages.

Gaitutils comes with a conda enviroment file that allows you to conveniently install all required packages into an environment (except btk). If you want to install the packages manually, see the Appendix instead.

Open Anaconda Prompt from Windows menu. Download the environment specification by giving the command:

    curl -O http://raw.githubusercontent.com/jjnurminen/gaitutils/master/environment.yml

Alternatively, if `curl` does not work, download `environment.yml` by visiting the link given in the above command and saving the file. Make sure that it is saved under the correct filename - the browser save dialog may change the name. Then create the environment by typing:

    conda env create -f environment.yml

To activate the environment in Anaconda Prompt, type

    conda activate gaitutils

This will activate the environment for the current session only. For instructions on how to activate it every time you open the shell, see the Appendix. 

## Verification

To verify your installation is ok, type:

    python -c 'import gaitutils'

which should run without any error messages.

## Starting the menu

After activating the environment, you can run

    gaitmenu

to start the graphical user interface to gaitutils. To create a desktop shortcut, type

    gaitmenu_create_shortcut

## Installing btk

If you want to be able to read c3d files directly, you need to install the btk Python bindings. For use with Nexus only, this step is not necessary.

Download and run the installer from https://pypi.python.org/pypi/btk/0.3#files. Choose the 32- or 64-bit version according to which Conda version you installed.

The btk installer always puts the package into the conda root environment. Thus, after installation you need to copy the folder `C:\Anaconda2\Lib\site-packages\btk` into `C:\Anaconda2\envs\gaitutils\Lib\site-packages\btk` (modify paths depending on where you installed Anaconda)

## Updating the package

To update, give the command
    
    pip install --upgrade gaitutils


# Usage

In addition to the graphical user interface, you can import the package in your own Python scripts. Launch IPython or the Spyder IDE that comes with Anaconda and try the following examples:

## Plotting Plug-in Gait lower body kinematics

Gaitutils comes with some standard layouts, such as lower body kinematics.

    import gaitutils

    pl = gaitutils.Plotter()
    pl.open_nexus_trial()
    pl.layout = gaitutils.cfg.layouts.lb_kinematics
    pl.plot_trial(model_cycles='all')

Result:

![](https://user-images.githubusercontent.com/8491321/48778450-de853700-ecdd-11e8-8944-19c17b8d7e9d.png)

## Defining your own layouts for plotting

Layouts are defined as lists of lists, where the inner lists are rows of variables. For example:

    pl = gaitutils.Plotter()
    pl.open_nexus_trial()
    pl.layout = [['HipPowerZ', 'KneeMomentX', 'KneeMomentY'], ['HipMomentX', 'HipMomentY', 'HipMomentZ']]
    pl.plot_trial()

Result:

![](https://user-images.githubusercontent.com/8491321/49513716-9435b580-f89a-11e8-8ba3-4c18ef39c38a.png)

By default, only gait cycles that begin with valid forceplate contact are plotted for kinetics variables.

## Plotting EMG data

First, you need to configure your EMG device name. See the "Package configuration" below. Also, configure the channel labels to get nicer plots.

To plot EMG data, you can then include EMG channel names into the layout. For example: 

    pl.layout = [['LGlut', 'RGlut'], ['LHam', 'RHam'], ['LRec', 'RRec']]
    pl.plot_trial()

![](https://user-images.githubusercontent.com/8491321/49514079-aebc5e80-f89b-11e8-94a4-419288d4c337.png)

## Tagging trials for plotting

You can mark ("tag") trials in Eclipse for consistency plots etc. By default, the tags can be written into Eclipse Notes or Description fields (this can be configured). The default tags are T1, T2, T3, T4; you can change tags in the config. The consistency plots will gather all tagged trials and superpose them on one plot.

## Extracting data from a gait trial in Python

To do your own data processing in Python, you can extract trial data as numpy arrays.

Load a gait trial in Nexus. Run at least reconstruct, label and the Plug-in Gait model. Also mark some foot strikes and toeoffs (at least one gait cycle).

Loading the trial into Python:

    import gaitutils

    tr = gaitutils.trial.nexus.trial()
    print tr

Result:

     <Trial | trial: 2018_11_14_seur_paljal_AH02, data source: <ViconNexus.ViconNexus instance at 0x000000000DE62648>, subject: Aamu, gait cycles: 6>

Extracting some marker data as Nx3 NumPy array:

    t, mdata = tr.get_marker_data('RASI')

Extracting Plug-in Gait outputs:

    t, mdata = tr.get_model_data('LPelvisAnglesX')

These will give frame-based data for the whole trial. `t` gives the frame number and has length equal to the data. To get data normalized to the first gait cycle, do:

    tr.set_norm_cycle(0)
    t, mdata = tr.get_model_data('LPelvisAnglesX')

Note that cycle numbering is 0-based. Now `t` is the percentage of gait cycle 0..100%.

`get_cycles` can be used to get a specific gait cycle. For example, to normalize to first cycle with right context and forceplate contact, do:

    cycles = tr.get_cycles({'R': 'forceplate'})  # returns all gait cycles on R that start with forceplate contact
    cyc = cycles[0]  # pick the 1st one
    t, mdata = tr.get_model_data('LPelvisAnglesX')  # extract cycle normalized data

## Autoprocessing

The autoprocessing functionality is intended for processing of dynamic trials in gait sessions (may also work for running, but less tested). It works in conjunction with Vicon Nexus and performs the following tasks:

* run preprocessing pipeline(s)
* evaluate forceplate contact for each forceplate and mark the corresponding Eclipse database fields
* mark gait events (foot strike and toeoff)
* run dynamic model(s)
* write trial info (processing results) into Eclipse, e.g. Description or Notes field

You should first create two pipelines in Nexus, called "Preprocessing" and "Dynamic model". The first should yield filtered marker trajectories, i.e. it should perform reconstruct, label and filter operations. You may also want to filter analog (forceplate) data. The "Dynamic model" pipeline should run any modelling operations, e.g. Plug-in Gait. Save operations are not needed in either pipeline.

In Nexus Data management window, browse to the session you want to process. Make sure the static trial has been processed so that labeling works for dynamic trials. Start up the gaitutils menu (see below). Select "Autoprocess session" or "Autoprocess single trial". The event detection is more accurate when processing the whole session, since it uses session level statistics.

You can improve the accuracy of forceplate detection by including foot lengths into your subject info (labeling skeleton template). In Nexus, click on the subject and select "Add parameter..." Add parameters called RightFootLen and LeftFootLen with the unit set as mm. Empty out all parameters and save the labeling skeleton as a new template. When taking subject measurements, measure the maximum length of the foot (or shoe) from heel to toe.

## Launching the menu and other scripts

After installation and activating the Python environment (e.g. in Anaconda Prompt), you should be able to run command-line scripts included within the package. To start a graphical menu, type

    nexus_menu.py

which should show the following window:

![](https://user-images.githubusercontent.com/8491321/48777976-b5b07200-ecdc-11e8-9924-7527b65e3060.png)

There are other command line scripts. See the `nexus_scripts` directory of the package for examples.

# Package configuration

The first import of the package (see 'Verification' above) should create a config file named `.gaitutils.cfg` in your home directory. You can edit the file to reflect your own system settings.

The most important settings to customize are described below, by section:

## [general]

If you want to plot normal data for Plug-in Gait variables, edit `normaldata_files` to reflect the path to your normaldata file. `.gcd` and `.xlsx` (Polygon normal data export) file formats are supported.

## [emg]

Set `devname` to name of your EMG device shown in Nexus (for example 'Myon EMG'). When reading data from Nexus, analog devices cannot be reliably identified except by name. This setting does not affect reading c3d files.

`channel_labels` has the following structure: `{'ch1': 'EMG channel 1', 'ch2': 'EMG channel 2', ...}` Edit `ch1`, `ch2` etc. to match your EMG channel names (as shown in Nexus). Edit the descriptions as you desire. Partial matches for channel names are sufficient, e.g. if you have a channel named 'RGas14' in Nexus you can specify the name as 'RGas'. In case of duplicate names, there is a warning and the shortest matching name will be picked.

## [plot]

`default_model_cycles` and  `default_emg_cycles` specify which gait cycles to plot. The options are

* `'all'`: plot all gait cycles
* `'forceplate'`: plot all cycles that begin on valid forceplate contact
* `'1st_forceplate'`: plot first forceplate cycle
* `0`: plot first cycle (NOTE: explicit cycle numbering is zero-based!)
* A list, e.g. `'[0,1,2]'`: plots first to third cycles
* A tuple, e.g. `(forceplate, 0)`: plot forceplate cycles, or if there are none, first gait cycle

## [autoproc]

Set `eclipse_write_key` to e.g. `'DESCRIPTION'` to automatically update Eclipse fields after processing. Set it to None if you want to leave the Eclipse fields alone. The `enf_descriptions` determines what to write into the Eclipse field.

Set `events_range` to limit automatically marked events to certain coordinate range in the principal gait direction. 

## [layouts]

Layouts defines the predetermined plotting layouts. Defaults include layouts such as

    lb_kinematics = [['PelvisAnglesX', 'PelvisAnglesY', 'PelvisAnglesZ'],
                      ['HipAnglesX', 'HipAnglesY', 'HipAnglesZ'],
                      ['KneeAnglesX', 'KneeAnglesY', 'KneeAnglesZ'],
                      ['AnkleAnglesX', 'FootProgressAnglesZ', 'AnkleAnglesZ']]

This would be 4 rows and 3 columns of PiG variables. Rows are inside the inner brackets, separated by commas. You can add your own layouts. The variables can include any PiG variables and EMG channels.


# Appendix

## Updating the Python environment

In addition to the package, it's a good idea to also occasionally update the environment. This can be done by 

    conda update --all

## Activating the environment automatically - Windows shells

TODO

## Activating the environment automatically - bash-style shells

Create a file called `.bashrc` in your home directory. Put the following lines there:

    . /c/Anaconda2/etc/profile.d/conda.sh
    conda activate gaitutils

These commands will activate the gaitutils enviroment whenever you open git bash. Change `c/Anaconda2` to your Anaconda install directory. `c` is the drive letter.

## Installing Git for Windows

Installing the git version control system allows you to use the latest package version directly from the repository, so there is no need to wait for PyPi releases of the package. With Git for Windows, you also get a minimal Unix-style environment with a bash shell. This can be more convenient than Windows native shells. See https://gitforwindows.org/

## Using gaitutils cloned from version control

NOTE: if you already installed via the environment, you should first do:

    pip uninstall gaitutils

Open up the git bash shell. Inside the shell, change the directory to wherever you want to install (`cd directory`) and clone the repository by typing

    git clone https://github.com/jjnurminen/gaitutils

If you get a connection error, you may need to set an HTTP proxy first. This can be permanently configured for git by typing:

    git config --global http.proxy http://myproxy.org:8080
    git config --global https.proxy https://myproxy.org:8080

Replace `myproxy.org` and 8080 by whatever proxy/port you are using.

Set up the package for use by typing

    python setup.py develop

To update your local copy, just run

    git pull

in the package directory. This will get the latest changes from the GitHub repository.


