# SIP HTML5 Client DEVELOPMENT Snapshot

SIP HTML5 Client DEVELOPMENT Snapshot on **switchon.cismet.de**

## cids Servers
cids Server instances on **switchon.cismet.de**

### cids-custom-switchon-server
- Path: ``/home/demo/switchonRestDistribution/server/switchon``
- Database: ``jdbc:postgresql://localhost:5434/switchon_dev`` 
- Endpoint: ``http://switchon.cismet.de/switchon_server/binary``

**Building:**

``cd /home/demo/switchonRestDistribution/gen``

``./update``

**Starting:**

``cd /home/demo/switchonRestDistribution/server/switchon``

``# check that the switchon_server_v1.pid file does not exist or contain a running pid anymore``

``./consoleHeadless_gen.sh start``

``# the stdout is redirected to switchon_server_v1.out``

**Stopping:**

``cd /home/demo/switchonRestDistribution/server/switchon``

``./consoleHeadless_gen.sh stop``

### cids-server-rest -legacy
- Path: ``/home/demo/switchonRestDistribution/server/switchon_rest``
- cids Service: ``http://localhost:9987/callserver/binary``
- Endpoint: ``http://switchon.cismet.de/legacy-rest1/``

**Building:**

``cd /home/demo/switchonRestDistribution/gen_rest``

``./update``

**Starting:**

``cd /home/demo/switchonRestDistribution/server/switchon_rest``

``# check that the switchon_rest_server_v1.pid file does not exist or contain a running pid anymore``

``./consoleHeadless_gen.sh start``

``# the stdout is redirected to switchon_rest_server_v1.out``

**Stopping:** 

``cd /home/demo/switchonRestDistribution/server/switchon_rest``

``./consoleHeadless_gen.sh stop``

### SIP HTML5 Client
**Development Snapshot** of the SIP HTML5 Client on **switchon.cismet.de**.
- Automated Build: https://ci.cismet.de/job/sip-html5/
- URL: ```http://switchon.cismet.de/sip-snapshot/```

# SIP HTML5 Client BETA
The preview version of the new SIP Client on **www.water-switch-on.eu**.

## cids Servers
See https://github.com/switchonproject/cids-custom-switchon/wiki/SIP-Releases#cids-servers
**Note:** Server have to be deployed on www.water-switch-on.eu. See https://github.com/switchonproject/cids-custom-switchon-server/issues/34

### SIP HTML5 Client

#### ALPHA Release

- Path: ```/var/www/html/sip-webclient/sip-alpha```
- URL: ```http://tl-ap001.xtr.deltares.nl/sip-webclient/sip-alpha```

#### BETA Release

- Path: ```/var/www/html/sip-webclient/sip-beta```
- URL: ```http://tl-ap001.xtr.deltares.nl/sip-webclient/sip-beta```

### cids-server-rest -legacy (base for SIP HTML5 Client, bases on SIP Expert Server)
- Path: ``/data/html5Dist/server/switchon_rest``
- Endpoint: ``http://tl-ap001.xtr.deltares.nl/switchon_server_rest/``

**Building:**

``cd /data/html5Dist/gen_rest``

``./update``

**Starting:**

``service switchon_server_rest start`` -- requires pw of switchon_service user

``# the stdout is redirected to switchon_server_rest.out``

**Stopping:** 

``service switchon_server_rest stop`` -- requires pw of switchon_service user


# SIP Expert GUI & API
Current SIP Expert GUI Release on www.water-switch-on.eu.

## cids Server

### cids-custom-switchon-server

- Path: ```/data/gitwork/currentDist/src/switchonDist/server/switchon```
- Database: ``jdbc:postgresql://tl-pg016.xtr.deltares.nl:5432/switchon``
- Endpoint: ``http://tl-ap001.xtr.deltares.nl/switchon_server_v3/binary``

**Starting:**

``service switchon_server_expert start`` (needs auth for user ``switchon_service`` if not done as ``root``, starts automatically on runlevel 3, 4 and 5)

**Stopping:** 

``service switchon_server_expert stop`` (needs auth for user ``switchon_service`` if not done as ``root``)

**Building:** 

``cd /data/gitwork/currentDist/gen``

``./update``

## cids Navigator

*Temporarily changed the cids server the SIP Expert GUI on is connecting to to an instance on switchon.cismet.de. This allows us to insert new meta-data into the ``switchon_dev`` Meta-DB on switchon.cismet.de first before applying the changes to the published Meta-Data Master Repository on water-switch-on.eu. In consequence, changes made to the Meta-Data Repository made with the Export GUI are not visible on ALPHA and BETA releases of the SIP HTML5 Client on water-switch-on.eu. Instead the DEV client can be used to review the ```http://switchon.cismet.de/sip-snapshot/```*

- Path: ```/data/gitwork/currentDist/src/switchonDist/client/switchon```
- URL: ```http://tl-ap001.xtr.deltares.nl/current/client/switchon/cids-custom-switchon-1.0-SNAPSHOT-
starter.jnlp```
- Service: ```http://switchon.cismet.de/switchon_server/binary```

**Building:** 

``cd /data/gitwork/currentDist/gen``

``./update``

**NOTE**: If there is a certificate issue, e.g. invalid signature, etc. execute also

``./signAll.sh``

in order to make sure the proper signature is in every jar. Please also note that the sign scripts require the executing user to have the keystore available at ``~/cismet_keystore`` and a file containing the password available at ``~/keystore_pw``. This is a security related setting as the files should be well protected in order to not allow others to see the cismet internal password.

# pyCSW Prototype

pyCSW instance for demonstration and testing purposes on www.water-switch-on.eu.
**WARNING:** Due to severe performance problems, the pyCSW instance is currently connected to a static data table. Update triggers have to be provided!

- Path: ```/data/pycswNstuff/pycsw```
- Config File: ``/data/pycswNstuff/pycsw/default.cfg`` 
- Database: ``tl-pg016.xtr.deltares.nl:5432/switchon`` // yes, the new PG 9.x switchon DB!
- Table (!): ``pycsw.data_table`` // see [#7](https://github.com/switchonproject/cids-custom-switchon-server/issues/7) for an explanation
- URL: ``http://tl-ap001.xtr.deltares.nl/demo_csw``

**Starting:**

``service switchon_csw_v2 start`` (needs auth for user ``switchon_service`` if not done as ``root``, starts automatically on runlevel 3, 4 and 5)

**Stopping:**

``service switchon_csw_v2 stop`` (needs auth for user ``switchon_service`` if not done as ``root``)
