## Finding Datasets
All datasets are available via OPeNDAP on the COMT thredds server at:  
http://comt.sura.org/thredds
* Browse the catalog and drill down to the OPeNDAP Data URL and then copy that URL to the clipboard.   
* Use the OPeNDAP Data URL like you would a local netcdf file name.   
* To examine the contents of the OPeNDAP Data URL in your browser, add an '.html' on to the end.   You will get a `404 not found` error if you don't.
* You can also search the [NGDC Geoportal](http://www.ngdc.noaa.gov/geoportal) using terms such as:
 `(FVCOM OR ADCIRC) AND Inundation NOT 3D`

## Use Wakari Enterprise Python on the COMT server
* Location: https://comt.sura.org:3690 
* Ask rsignell@usgs.gov for an account
* Benefits: performs computations close to the data and you don't need to install anything on your computer
## Use the free Anaconda Python Distribution on your local machine
* You don't have to, but it makes life a lot easier, as 100s of packages are available (NetCDF4-Python is already installed, `conda install basemap` installs basemap...) 
* Install Iris on linux and mac (Iris doesn't work on windows yet)

## COMT Python Examples 
* Python contributions by COMT members at https://github.com/ioos/comt/tree/master/python

## Getting help
* Create a issue.  Example: https://github.com/ioos/comt/issues/26