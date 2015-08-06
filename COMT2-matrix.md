---
<a name="cb_hypoxia"/>
## CB Hypoxia
### variables
|variable|description|CF standard_name|units|
|--------|-----------|----------------|-----|
|DO|*dissolved oxygen*|||
### models
|model|PoR|online|notes|
|-----|---|------|-----|
|CHESROMS_1termDO_2004-2005_surfsat|2004-2005|:white_check_mark:||
|ChesROMS_1termDO_1984-2013|1984-2012|:white_check_mark:||
|NOAACSDL_ROMS|2004-2005|:white_check_mark:||
|VIMS_CHesROMS-ECB|2001-2006|:white_check_mark:|first time step is repeated in last value|

---
<a name="gom_hypoxia"/>
## GOM Hypoxia
### variables
|variable|description|CF standard_name|units|
|--------|-----------|----------------|-----|
|T<sub>*bot*</sub>|*bottom temperature*|||
|DO|*dissolved oxygen*|||
|BL<sub>*bot*</sub>|*bottom boundary layer*|||
### models
|model|PoR|online|notes|
|-----|---|------|-----|
|DAL ROMS simpleO2model run_regular_SOC_small_grid|2005-2006|:white_check_mark:|no BL<sub>*bot*|
|DAL ROMS simpleO2model run_regular_SOC_large_grid|2005-2006|:white_check_mark:|no BL<sub>*bot*, grid in separate file|
|DAL ROMS simpleO2model run_SOC_with_fixed_temperature_small_grid|2005-2006|:white_check_mark:|no BL<sub>*bot*|
|DAL ROMS simpleO2model run_SOC_with_fixed_temperature_large_grid|2005-2006|:white_check_mark:|no BL<sub>*bot*, grid in separate file|
|EPA_GEM||:x:|sample data only|
|LSU FVCOM simpleO2model run_regular_SOC|2005-2006|:x:|latitude & longitude have projected values, no BL<sub>*bot*|
|LSU FVCOM simpleO2model run_SOC_with_fixed_temperature|2005-2006|:x:|latitude & longitude have projected values, no BL<sub>*bot*|

---
<a name="pr_inundation"/>
## PR Inundation
### variables
|variable|description|CF standard_name|units|
|--------|-----------|----------------|-----|
|zeta|*sea surface height*|||
### models
|model|PoR|online|notes|
|-----|---|------|-----|
|||||

---
<a name="uswc_integration"/>
## US West Coast Integration
### variables
|variable|description|CF standard_name|units|
|--------|-----------|----------------|-----|
|zeta|*sea surface height*|||
### models
|model|PoR|online|notes|
|-----|---|------|-----|
|||||

---
## Links
[COMT2 THREDDS Data Server](http://comt.sura.org/thredds/catalog/comt2/catalog.html)

## Contact
contact @brianmckenna brian.mckenna@rpsgroup.com