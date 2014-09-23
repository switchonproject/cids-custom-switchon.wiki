### Integration Base Instances that are currently in use ###

| Server | Name                     | PG Version | Contents                                        | Purpose |
|--------|--------------------------|------------|-------------------------------------------------|---------|
|nibbler | SWITCH-ON_Enrichment-XI2 | 9.3/2.1    | imported (batch and GDrive), modified and manually added resources. | local testing and development|
|nibbler | SWITCH-ON_Enrichment-... | 9.3/2.1    | | Fabian's local testing and development databases.|
|switchon-virtualbox| switchon | 9.3/2.1    | imported, corrected and verified batch-resources, read only! **MASTER DB**| local import verification |
|switchon-virtualbox| switchon_showcase | 9.3/2.1    | copy of switchon + modified and added resources| demonstration showcases, including edit and add meta-data |
|tl-ap001.xtr.deltares.nl| switchon_demo | 8.4/1.5    | demo data, read only! | **is currently used for SIP v2 public release**|
|tl-ap001.xtr.deltares.nl| switchon_v1 | 8.4/1.5    | imported batch-resources (**not** corrected and verified)| **currently used by SIP V2 release!**
|tl-ap001.xtr.deltares.nl| switchon_v2 | 8.4/1.5    | empty | New cids DB structure created by Fabian|
|tl-pg016.xtr.deltares.nl| switchon | 9.3/2.1    | copy of switchon-virtualbox/switchon, read only!| **should be used for SIP v2 public release!**|
|Demo Notebook| switchon | 9.3/2.1    | imported, corrected and verified batch-resources, read only! | local import verification |
|Demo Notebook| switchon_showcase | 9.3/2.1    | copy of switchon + modified and added resources| demonstration showcases, including edit and add meta-data |

### pyCSW Views that are currently available ###

| Name| Database| Type | pyCSW | Purpose and Contents|
|--------|--------------------------|------------|-------------------------------------------------|---------|
|public.pycsw_viewii| tl-ap001.xtr.deltares.nl:switchon_v1 | View    | no | is not used!|
|public.pycsw_viewii| tl-ap001.xtr.deltares.nl:switchon_v1 | Table    | no | is not used!|
|pycsw.pycsw_view| tl-pg016.xtr.deltares.nl:switchon | View | no | is not used since it is too slow!|
|pycsw.data_table| tl-pg016.xtr.deltares.nl:switchon | Table    | yes | static copy of pycsw_view, used by pyCSW instance!|




