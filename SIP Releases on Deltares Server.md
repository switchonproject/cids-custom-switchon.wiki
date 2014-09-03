# SIP v1 Demonstrator
SIP Demonstrator V1. Shows some examples of SIP (cids) capabilities. Uses demo data which is not related to SWITCH-ON.

## cids Server

Path: ``/data/gitwork/cids-custom-switchon/src/switchonDist/server/switchon``

Database: ``jdbc:postgresql://localhost:5432/switchon_demo`` 

Starting: ``nohup ./consoleHeadless_gen.sh start``

Stopping: ``nohup ./consoleHeadless_gen.sh stop``


## cids Navigator

Path: ```/data/gitwork/cids-custom-switchon/src/switchonDist/client/switchon```

URL: ```http://tl-ap001.xtr.deltares.nl/switchonDist/client/switchon/cids-custom-switchon-1.0-SNAPSHOT-starter.jnlp```

# SIP v2 Early Prototype
Early Prototype of the SIP v2. Implements several of the generic use cases defined by WP2. Main purpose of this release testing and validating the meta-data batch import. Uses imported meta-data of external resources.

## cids Server

Path: ```/data/gitwork/cids-custom-switchon/src/switchonDist/server/switchon```

Database: ``jdbc:postgresql://127.0.0.1:5432/switchon_v1``

Starting: ```nohup ./consoleHeadless_gen.sh start```

Stopping: ```nohup ./consoleHeadless_gen.sh stop```

## cids Navigator

Path: ```/data/gitwork/cids-custom-switchon-20140805/src/switchonDist/client/switchon```

URL: ```http://tl-ap001.xtr.deltares.nl/switchonDist_v2/client/switchon/cids-custom-switchon-1.0-SNAPSHOT-starter.jnlp```

# pyCSW Early Prototype

pyCSW instance for demonstration and testing purposes

Path: ```/home/hewerf/pycswNstuff/pycsw```

Database: ``jdbc:postgresql://127.0.0.1:5432/switchon_v1``

Table/View: ``pycsw_view``

URL: ``http://tl-ap001.xtr.deltares.nl/demo_csw``

Starting: ```/home/hewerf/startcsw```

Stopping: ```...```
