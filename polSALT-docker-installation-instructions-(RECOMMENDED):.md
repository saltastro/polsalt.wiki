The Beta and Gamma versions of polSALT (currently available on GitHub) and pySALT version 0.5 have been installed on this Docker. 

_The Gamma version includes the PG0900 support for the new calibrations and now also enables data reduction for science data taken with the PG0700 grating._

# Installation on Ubuntu:

* In a terminal, type `sudo apt update`
* Install the Docker container using `sudo apt install docker.io`
* Create a folder where the SALT FITS files will be placed: `mkdir /home/<username>/fits`
* Copy the FITS files you want to reduce to this folder.
* Run the Docker container using the command: `sudo bash polsalt-run.sh`
  * **Beta version:** Download the polsalt-run.sh [here](https://cloudcape.saao.ac.za/index.php/s/O5R4RRJCS1cTogk)
  * **Gamma version:** Download the polsalt-run_gamma.sh [here](https://cloudcape.saao.ac.za/index.php/s/ONJvtDWJknAl8Bs)
* Once in the Docker container, you will find the polsalt directory, and this is where the software is installed.
* Run the following command: 
  * **Beta version:** `cp /polsalt/scripts/reducepoldata_sc.py /polsalt/scripts/personal/reducepoldata_sc.py` 
  * **Gamma version:** `cp /polsalt/scripts/reducepoldata_gamma.py /polsalt/scripts/personal/reducepoldata_gamma.py` 
  * **Important note:** The reducepoldata_XX.py script is the main reduction script of the software and users sometimes need to edit this script. With the above command the user creates a copy of this file and can edit it in a separate folder (/polsalt/scripts/personal/). Your own code can also be placed here.
* To run the polSALT software on your data, use the following: `python polsalt/scripts/personal/reducepoldata_XX.py /pysalt/YYYYMMDD`, where XX refers to either the Beta or Gamma version of the script  
  * Note that /pysalt in the above command is a symbolic link pointing the docker to the user's data folder.
 
# Installation on Mac:

Not yet available. The docker for this OS is still being developed.