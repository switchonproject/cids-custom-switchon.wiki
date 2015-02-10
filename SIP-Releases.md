# SIP HTML5 Client ALPHA Preview
The preview version of the new SIP Client.

## cids Servers
cids Server instances on **switchon.cismet.de**

### cids-custom-switchon
Path: ``/data/gitwork/cids-custom-switchon/src/switchonDist/server/switchon``
Database: ``jdbc:postgresql://localhost:5432/switchon_demo`` 
Endpoint: ``http://localhost:9987/callserver/binary``

Building:
``cd /home/demo/switchonRestDistribution/gen``

``./update``

Starting: 
``cd /home/demo/switchonRestDistribution/server/switchon``

``# check that the switchon_server_v1.pid file does not exist or contain a running pid anymore``

``./consoleHeadless_gen.sh start``

``# the stdout is redirected to switchon_server_v1.out``


Stopping: 
``cd /home/demo/switchonRestDistribution/server/switchon``

``./consoleHeadless_gen.sh stop``

### cids-server-rest -legacy
Path: ``/data/gitwork/cids-custom-switchon/src/switchonDist/server/switchon``
Endpoint: ``http://switchon.cismet.de/legacy-rest1/``

Building:
``cd /home/demo/switchonRestDistribution/gen_legacy``

``./update``

Starting: 
``cd /home/demo/switchonRestDistribution/server/switchon_rest``

``# check that the switchon_rest_server_v1.pid file does not exist or contain a running pid anymore``

``./consoleHeadless_gen.sh start``

``# the stdout is redirected to switchon_rest_server_v1.out``


Stopping: 
``cd /home/demo/switchonRestDistribution/server/switchon_rest``

``./consoleHeadless_gen.sh stop``


## SIP HTML5 Client

Path: ```/var/www/html/sip-webclient/sip-alpha```

URL: ```http://tl-ap001.xtr.deltares.nl/sip-webclient/sip-alpha```


# SIP v1 Demonstrator
SIP Demonstrator V1. Shows some examples of SIP (cids) capabilities. Uses demo data which is not related to SWITCH-ON.

## cids Server

Path: ``/data/gitwork/cids-custom-switchon/src/switchonDist/server/switchon``

Database: ``jdbc:postgresql://localhost:5432/switchon_demo`` 



Starting: ``service switchon_server_v1 start`` (needs auth for user ``switchon_service`` if not done as ``root``, starts automatically on runlevel 3, 4 and 5)

Stopping: ``service switchon_server_v1 stop`` (needs auth for user ``switchon_service`` if not done as ``root``)


## cids Navigator

Path: ```/data/gitwork/cids-custom-switchon/src/switchonDist/client/switchon```

URL: ```http://tl-ap001.xtr.deltares.nl/switchonDist/client/switchon/cids-custom-switchon-1.0-SNAPSHOT-starter.jnlp```

# SIP v2 Early Prototype
Early Prototype of the SIP v2. Implements several of the generic use cases defined by WP2. Main purpose of this release testing and validating the meta-data batch import. Uses imported meta-data of external resources.

## cids Server

Path: ```/data/gitwork/cids-custom-switchon/src/switchonDist/server/switchon```

Database: ``jdbc:postgresql://127.0.0.1:5432/switchon_v1``

Starting: ``service switchon_server_v2 start`` (needs auth for user ``switchon_service`` if not done as ``root``, starts automatically on runlevel 3, 4 and 5)

Stopping: ``service switchon_server_v2 stop`` (needs auth for user ``switchon_service`` if not done as ``root``)

## cids Navigator

Path: ```/data/gitwork/cids-custom-switchon-20140805/src/switchonDist/client/switchon```

URL: ```http://tl-ap001.xtr.deltares.nl/switchonDist_v2/client/switchon/cids-custom-switchon-1.0-SNAPSHOT-starter.jnlp```

# pyCSW Early Prototype

pyCSW instance for demonstration and testing purposes.
**WARNING:** Due to severe performance problems, the pyCSW instance is currently connected to a static data table. Update triggers have to be provided!

Path: ```/data/pycswNstuff/pycsw```

Config File: ``/data/pycswNstuff/pycsw/default.cfg`` 

Database: ``tl-pg016.xtr.deltares.nl:5432/switchon`` // yes, the new PG 9.x switchon DB!

Table (!): ``pycsw.data_table`` // see [#7](https://github.com/switchonproject/cids-custom-switchon-server/issues/7) for an explanation

URL: ``http://tl-ap001.xtr.deltares.nl/demo_csw``

Starting: ``service switchon_csw_v2 start`` (needs auth for user ``switchon_service`` if not done as ``root``, starts automatically on runlevel 3, 4 and 5)

Stopping: ``service switchon_csw_v2 stop`` (needs auth for user ``switchon_service`` if not done as ``root``)
