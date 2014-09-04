## PostreSQL
### Meta-Data Batch Import

**TODO:** (Fabian)
* Where are the import scripts?
* What are the processing steps (TSV->temp tables ->)?
* Database requirements (versions)?

### Database Export / Import

**TODO:** (Fabian)
* How the export a database, e.g. from switchon-virtualbox
* How to import the database, e.g. to tl-pg016.xtr.deltares.nl?
* with pgdump/pgadmin? What are the correct settings, e.g. tar, simple, ... ?
* Are any further processing steps required? What about indexes, triggers, views, etc?
* There is a batch export script in https://github.com/switchonproject/cids-custom-switchon-server/tree/dev/src/model that should be updated

### Database Common Functions
**TODO:** (???)
* There are some (cids functions) that need to be run to initialise a database, e.g. to update indexes.
Describe them here.

## pyCSW
### pyCSW Modification
**TODO:** (Fabian)
* Which modifications have been made to the pyCSWCode?
* How and why?
* Workarounds? Pull request?
* Refer to this issue: https://github.com/switchonproject/cids-custom-switchon-server/issues/8

### pyCSW Configuration
To configuration the pycsw, there is file named "default.cfg" in the main directory of the CSW.
``/home/hewerf/pycswNstuff/pycsw`` on Deltares
``/home/switchon/pycsw/pycsw`` on the VM
In thisfile one can change the configurations for the pyCSW.
To change the database and table, which the pyCSW is using, one can find the "database" and the "table" property in this file, which has to be changed to reflect the now to use database and table.
Changes to the configfile can be made while the pyCSW is still running, and one doesn't need to restart the pyCSW for it to load the new configurations.

### SIP
## Server Configuration
**TODO:** (Pascal)
* How to change the database 
* How to change the RMI port when multiple instances have to be deployed

## Client Configuration
**TODO:** (Pascal)
* configure server



