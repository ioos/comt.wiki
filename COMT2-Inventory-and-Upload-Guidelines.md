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
* output directory
* NcML file (to aggregate the contents of the output directory)
* Metadata document

An *input* directory should be included if there are any inputs that are not shared in parent directories. CI will create and/or link all inputs from parent directories when the model(s) are included in catalog.

From the above example:
```
Hurricane_Ike_2D_final_run_with_waves
    00_dir.ncml                                1.8 Kbytes 2014-01-30T13:06:25Z
    Input/
    Model_Metadata_Ike.ULLR2D.wva.e4.docx    20.44 Kbytes 2013-02-11T15:04:36Z
    Output/
```

<a name="upload"/>
## Upload Dataset(s)



### FTP(SFTP) access

Uploading of new datasets can be done via [SFTP](http://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol).

To connect, please use `sura_ftp` for username.  Contact Rich Signell (rsignell@usgs.gov) for the password.

host: comt.sura.org  
port: 22

#### example command line access
```
$ sftp sura_ftp@comt.sura.org
Connecting to comt.sura.org...
sura_ftp@comt.sura.org's password:
sftp> ls
comt_2  
sftp> cd comt_2
sftp> ls
README  cb_hypoxia  gom_hypoxia  pr_inundation_tropical  usw_integration
```
### GridFTP access
For large datasets (e.g. > 100GB), please use GridFTP, which is designed for this purpose.  It can automatically handle network timeouts, and checks to make sure the transferred dataset is identical to the source.  It has a one time setup of [Globus Connect Personal](https://www.globus.org/globus-connect-personal) that takes about 5 minutes, which is a lot shorter than dealing with problems when your sftp transfer hangs in the middle and you have to start over.   Here's a short video that walks you through the process: https://www.youtube.com/watch?v=EIblYHNHjPM.   When you are ready to transfer files, connect to the "ioos#comt" endpoint, using the username `sura_ftp` and the password as described above. 


## Directory structure

COMT2 inventory will be located in the `comt_2` directory.

Within `comt_2`, there are 4 project directories

| Project Name                             | project directory      |
|:-----------------------------------------|:---------------------- |
| Chesapeake Bay Hypoxia Modeling          | cb_hypoxia             |
| Gulf of Mexico Hypoxia Modeling          | gom_hypoxia            |
| USVI/PR Inundation, Surge, Wave Modeling | pr_inundation_tropical |
| West Coast Modeling Integration          | usw_integration        |

Each organization will be responsible for creating a directory for their organization and model within the relevant project directory with the following convention:

ORGANIZATION_MODEL

* please do not include spaces
* shorten the names where possible 

#### example
| Organization | Model       |
|:-------------|:------------|
| **COMTCI**   | *TESTMODEL* |
| UNC          | ADCIRC      |
| UND          | ADCIRCSWAN  |

The COMTCI organization, which has run TESTMODEL for the 'Chesapeake Bay Hypoxia Modeling' project would have created a directory

`/comt_2/cb_hypoxia/COMTCI_TESTMODEL`

## Contact CI

When your dataset(s) have been uploaded with the expected directory structure and NcML file, please contact CI for testing. Once CI has validated the NcML, the dataset(s) can be included in the COMT2 catalog.

## Loading datasets without CI help
Once you understand how to create validated NcML, you can add datasets without CI help.  Go to this [Testbed Inventory on Google Drive](https://docs.google.com/spreadsheet/ccc?key=0AmAEVaW9GoHedFZHU3Z4c1pyMkozWmJxSUlGSDk3eVE&usp=drive_web#gid=0) and click on the `comt_2_current` tab at the bottom.  Add a row for your datasets, possibly copying another row as a template.  The fields in yellow get used in the [THREDDS COMT2 Thredds catalog](http://comt.sura.org/thredds/comt_2_current.html), which is generated every hour using the datasets found in this inventory document. 