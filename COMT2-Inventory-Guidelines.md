## FTP(SFTP) access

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
README                   cb_hypoxia               gom_hypoxia              pr_inundation_tropical   usw_integration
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