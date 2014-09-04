### Integration Base Instances that are currently in use ###

**TODO** (Fabian, Martin):
Clarify role of switchon and switchon_v2 on tl-ap001.xtr.deltares.nl. Delete data bases if not needed!

| Server | Name                     | PG Version | Contents                                        | Purpose |
|--------|--------------------------|------------|-------------------------------------------------|---------|
|nibbler | SWITCH-ON_Enrichment-XI2 | 9.3/2.1    | imported (batch and GDrive), modified and manually added resources | local testing and development|
|nibbler | SWITCH-ON_Enrichment-... | 9.3/2.1    | | Fabian's local testing and development databases.|
|switchon-virtualbox| switchon | 9.3/2.1    | imported, corrected and verified batch-resources, read only! | local import verification |
|switchon-virtualbox| switchon_showcase | 9.3/2.1    | copy of switchon + modified and added resources| demonstration showcases, including edit and add meta-data |
|tl-ap001.xtr.deltares.nl| switchon_demo | 8.4/1.5    | demo data, read only! | **is currently used for SIP v2 public release**|
|tl-ap001.xtr.deltares.nl| switchon | 8.4/1.5    | ??? | ???|
|tl-ap001.xtr.deltares.nl| switchon_v1 | 8.4/1.5    | imported batch-resources (**not** corrected and verified)| **currently used by SIP V2 release!**
|tl-ap001.xtr.deltares.nl| switchon_v2 | 8.4/1.5    | ??? | ???|
|tl-pg016.xtr.deltares.nl| switchon | 9.3/2.1    | copy of switchon-virtualbox/switchon, read only!| **should be used for SIP v2 public release!**|
|Demo Notebook| switchon | 9.3/2.1    | imported, corrected and verified batch-resources, read only! | local import verification |
|Demo Notebook| switchon_showcase | 9.3/2.1    | copy of switchon + modified and added resources| demonstration showcases, including edit and add meta-data |

### pyCSW Views that are currently available ###

**TODO** (Fabian):
Clarify role of views. **Delete views if not needed!**

| Name| Database| Type | pyCSW | Purpose and Contents|
|--------|--------------------------|------------|-------------------------------------------------|---------|
|pycsw_viewii| tl-ap001.xtr.deltares.nl:switchon_v1 | View    | ? | ?|
|pycsw_viewii| tl-ap001.xtr.deltares.nl:switchon_v1 | View    | ? | ?|

