### Integration Base Instances that are currently available ###

| Server | Name                     | PG Version | Contents                                        | Purpose |
|--------|--------------------------|------------|-------------------------------------------------|---------|
|switchon.cismet.de| switchon | 9.3/2.1    | imported, corrected and verified batch-resources **MASTER DB**| local import verification |
|switchon.cismet.de| switchon_dev | 9.3/2.1    | copy of switchon | development and experimentation db, currently used for SIP HTML ALPHA Release! |
|tl-ap001.xtr.deltares.nl| .obsolete.switchon_demo | 8.4/1.5    | demo data, read only! | **obsolete**|
|tl-ap001.xtr.deltares.nl| switchon_v1 | 8.4/1.5    | imported batch-resources (**not** corrected and verified)| **obsolete**
|tl-ap001.xtr.deltares.nl| switchon_v2 | 8.4/1.5    | empty | New cids DB structure created by Fabian, **obsolete**|
|tl-pg016.xtr.deltares.nl| switchon | 9.3/2.1    | copy of switchon.cismet.de/switchon| **used for SIP Expert GUI release!**|
|Demo Notebook| switchon | 9.3/2.1    | imported, corrected and verified batch-resources, read only! | local import verification |
|Demo Notebook| switchon_showcase | 9.3/2.1    | copy of switchon + modified and added resources| demonstration showcases, including edit and add meta-data |

### pyCSW Views that are currently available ###

| Name| Database| Type | pyCSW | Purpose and Contents|
|--------|--------------------------|------------|-------------------------------------------------|---------|
|public.pycsw_viewii| tl-ap001.xtr.deltares.nl:switchon_v1 | View    | no | is not used! **obsolete**|
|public.pycsw_viewii| tl-ap001.xtr.deltares.nl:switchon_v1 | Table    | no | is not used! **obsolete**|
|pycsw.pycsw_view| tl-pg016.xtr.deltares.nl:switchon | View | no | is not used since it is too slow!|
|pycsw.data_table| tl-pg016.xtr.deltares.nl:switchon | Table    | yes | static copy of pycsw_view, used by public pyCSW instance!|




