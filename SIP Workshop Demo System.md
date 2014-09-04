# SIP Workshop Demo System

The system is currently installed in a VirtualBox VM (Ubuntu 12.4). The hostname of VM is **switchon-virtualbox**.

## cids Server

**TODO (Martin)**: complete this

Path: ``/data/gitwork/cids-custom-switchon/src/switchonDist/server/switchon``

Database: ``jdbc:postgresql://localhost:5432/switchon_demo`` 

Starting: ``service switchon_server_v1 start`` (needs auth for user ``switchon_service`` if not done as ``root``, starts automatically on runlevel 3, 4 and 5)

Stopping: ``service switchon_server_v1 stop`` (needs auth for user ``switchon_service`` if not done as ``root``)


## cids Navigator

**TODO (Martin)**: complete this

Path: ```/data/gitwork/cids-custom-switchon/src/switchonDist/client/switchon```

URL: ```http://tl-ap001.xtr.deltares.nl/switchonDist/client/switchon/cids-custom-switchon-1.0-SNAPSHOT-starter.jnlp```

# SIP Demo Release 

**TODO (Martin)**: complete this

## cids Server

Path: ```/data/gitwork/cids-custom-switchon/src/switchonDist/server/switchon```

Database: ``jdbc:postgresql://127.0.0.1:5432/switchon_v1``

Starting: ``service switchon_server_v2 start`` (needs auth for user ``switchon_service`` if not done as ``root``, starts automatically on runlevel 3, 4 and 5)

Stopping: ``service switchon_server_v2 stop`` (needs auth for user ``switchon_service`` if not done as ``root``)

## cids Navigator

Path: ```/data/gitwork/cids-custom-switchon-20140805/src/switchonDist/client/switchon```

URL: ```http://tl-ap001.xtr.deltares.nl/switchonDist_v2/client/switchon/cids-custom-switchon-1.0-SNAPSHOT-starter.jnlp```

# pyCSW Demo System

**TODO (Fabian)**: complete this

pyCSW instance for workflow demonstration.

Path: ```/home/hewerf/pycswNstuff/pycsw```

Database: ``jdbc:postgresql://127.0.0.1:5432/switchon_v1``

Table (!): ``pycsw_view``

URL: ``http://tl-ap001.xtr.deltares.nl/demo_csw``

Starting: ``service switchon_csw_v2 start`` (needs auth for user ``switchon_service`` if not done as ``root``, starts automatically on runlevel 3, 4 and 5)

Stopping: ``service switchon_csw_v2 stop`` (needs auth for user ``switchon_service`` if not done as ``root``)


# GeoServer and ncWMS

Demo data and background layers for workshop

**TODO (Pascal)**: complete this

