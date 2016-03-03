In order to use polsalt, the [pysalt](https://github.com/saltastro/pysalt) package must be installed.   Currently, we suggest using the [Anaconda](https://www.continuum.io/downloads) package system for downloading and installing the dependent software especially if iraf is already installed.  This [script](https://github.com/saltastro/pysalt/wiki/Installing-with-Anaconda) includes instructions for installing pysalt along with anaconda. 

# For users

The following steps can be used to install the most update to date polsalt package for a user:

    git clone https://github.com/saltastro/polsalt.git
    cd polsalt
    python setup.py build
    python setup.py install

# For Developers

The development version of polsat can be downloaded from github and installed directory from the repository.   On github, we suggest the following steps.

1. Create your own fork of the repository

2. Clone the repository into your own computer.  This should be the link from your github fork created from the saltastro repository.  For user `crawfordsm`, this would be the following command:

    git clone https://github.com/crawfordsm/polsalt.git


3.  Install the repository in your own

     cd polsalt

     python setup.py develop

4.  As a shortcut to pull the latest updates, from this repository, you may want to add the following:
    
   git remote add upstream https://github.com/saltastro/polsalt.git

5.  Updates can be pulled by:

    git pull upstream master