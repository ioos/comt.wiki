## Overview
* [prepare dataset(s)](#prepare)
* [upload to COMT server](#upload)
* contact CI for testing and inclusion in **final** catalog

<a name="prepare"/>
## Preparing Dataset(s)

Each model simulation/configuration should be contained in it's own directory.

Please be descriptive so users browsing results at a later time are able to understand what the directory contains.

An example from [COMT1](http://comt.sura.org/thredds/catalog/comt_1_archive_full/inundation_tropical/UND_ADCIRC/catalog.html):
```
Hurricane_Ike_2D_final_run_with_waves/
Hurricane_Ike_2D_final_run_without_waves/
Hurricane_Ike_2D_preliminary_run_1_spinup/
Hurricane_Ike_2D_preliminary_run_2_spinup_without_advection_implicit_1s/
Hurricane_Ike_2D_preliminary_run_3_spinup_with_levees/
Hurricane_Ike_2D_preliminary_run_4_spinup_with_levees_and_river_flow/
Hurricane_Ike_2D_preliminary_run_5_tides_only/
Hurricane_Ike_2D_preliminary_run_6_without_waves_and_advection_implicit_1s/
```

Each model simulation/configuration should contain the following:
* input directory (*optional if parent directory contains shared input*)
* output directory
* NcML file (to aggregate the contents of the output directory)
* Metadata document

<a name="upload"/>
## Upload Dataset(s)

### FTP(SFTP) access

Uploading of new datasets can be done via [SFTP](http://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol).

To connect, please contact the CI team or your projects PI for username and password, then connect to the following server.

host: comt.sura.org  
port: 22

#### example command line access
```
$ sftp username@comt.sura.org
Connecting to comt.sura.org...
sura_ftp@comt.sura.org's password:
sftp> ls
comt_2  
sftp> cd comt_2
sftp> ls
README
cb_hypoxia
gom_hypoxia
pr_inundation_tropical
usw_integration
```

## Directory structure

COMT2 inventory will be located in the `comt_2` directory.

Within `comt_2`, there are 4 project directories

| Project Name                             | project directory      |
|:-----------------------------------------|:---------------------- |
| Chesapeake Bay Hypoxia Modeling          | cb_hypoxia             |
| Gulf of Mexico Hypoxia Modeling          | gom_hypoxia            |
| USVI/PR Inundation, Surge, Wave Modeling | pr_inundation_tropical |
| West Coast Modeling Integration          | usw_integration        |

Please read the following carefully. Each organization will be responsible for creating a directory for their organization and model within the relevant project directory with the following convention:

ORGANIZATION_MODEL

* please do not include spaces
* shorten the names where possible 

#### example
| Organization | Model       |
|:-------------|:------------|
| **COMTCI**   | *TESTMODEL* |
| UNC          | ADCIRC      |
| UND          | ADCIRCSWAN  |

So the COMTCI organization, which has run TESTMODEL for the 'Chesapeake Bay Hypoxia Modeling' project would have created a directory

`/comt_2/cb_hypoxia/COMTCI_TESTMODEL`