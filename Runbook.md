_Italics signify deletions from original runbook_

!!! Notes are marked in exclamation points !!!


# Deployment
## Preparing for changes
1. ITT to backup the accessnewpip database on the production OMP Server, including the jobs.

_2.ITT to create the following linked servers on the production OMP Server. Linked servers should be created using alias to prevent changes to code in the event that the server DNS names change._
_>- Create a linked server to the production GIS server with the alias GISDATA._
_>- Create a linked server to the production data warehouse server with the alias DATAPARKS._


!!! No longer necessary as we are consuming [SystemDB].[dbo].[TBL_PIP_SYNC] instead of creating vw_pip_sync on 009, it appears that the link between 009 and data.parks is already established in PROD !!!

## Deploying the changes to the production OMP server
### Create the tables
4. Run the tbl_temp_ref_allsites.sql script to create the tbl_temp_ref_allsites table.

5. Run the tbl_ref_allsites.sql script to create the tbl_ref_allsites table.

6. Run the tbl_ref_allsites_audit.sql script to create the tbl_ref_allsites_audit table.

7. Run the tbl_ref_allsites_nosync.sql script to create the tbl_ref_allsites_nosync table.

8. Run the tbl_pip_allsites.sql script to create the tbl_pip_allsites table.

9. Run the tbl_pip_allsites_audit.sql script to create the tbl_pip_allsites_audit table.

### Create the functions
_10. Run the fn_get_pipboro.sql script to create the function for getting the PIP formatted Borough._

_11. Run the fn_get_pipdistrict.sql script to create the function for getting the PIP formatted District._


!!! Peter wrote these functions out in [SystemDB].[dbo].[TBL_PIP_SYNC]. They do not need to be created as vw_pip_sync, the only place they appear, is no longer being used !!!

### Create or alter the views
_12. Run the vw_pip_sync.sql to create the view **REQUIRED** for the process to work._
_>- Please note that is a view that references data on the GISDATA server. If necessary, it could be moved to the ParksGIS Production server. If it were moved, the references to this view would need to be updated to include the linked server alias, database, schema and object name._

!!! No longer necessary as Peter has already created [SystemDB].[dbo].[TBL_PIP_SYNC] that will replace vw_pip_sync !!!

13. Run the ALLSITES.sql to alter the **EXISTING** allsites view.
 

!!! Note that this will delete/overwrite Allsites in PROD. As such we should not be executing the runbook during Inspector production times !!! 


### Create the stored procedures

14. Run the usp_m_tbl_temp_ref_allsites.sql script to create the usp_m_tbl_temp_ref_allsites user-defined stored procedure. 

!!! This was the stored procedure that was adjusted to accommodate [SystemDB].[dbo].[TBL_PIP_SYNC] !!!

15. Run the usp_m_tbl_ref_allsites.sql script to create the usp_m_tbl_ref_allsites user-defined stored procedure.

16. Run the usp_m_tbl_ref_allsites_nosync.sql script to create the usp_m_tbl_ref_allsites_nosync user-defined stored procedure.

17. Run the usp_m_tbl_pip_allsites.sql script to create the usp_m_tbl_pip_allsites user-defined stored procedure.

### Create the triggers
18. Run the trg_fi_tbl_ref_allsites.sql script to create the trg_fi_tbl_ref_allsites user-defined for insert trigger.

19. Run the trg_fu_tbl_ref_allsites.sql script to create the trg_fu_tbl_ref_allsites user-defined for update trigger.

20. Run the trg_fiud_tbl_pip_allsites.sql script to create the trg_fiud_tbl_pip_allsites user-defined for insert, update and delete trigger.

### Create the job
21. Run the job_pipsync.sql script to create the job.
>- Please note that the @owner parameter of the job and the attached scheduled time need to be updated by ITT. Line 45 should also be commented out.
>- Ideally OMP can be sent an email to indicate if the job wasn't run successfully.

!!! This step requires ITT to interact with the job file, I also want to confirm the proposed timing of this job relative to the systemDB job (which maters for recency of data relative to [SystemDB].[dbo].[TBL_PIP_SYNC], i.e. one vs. two days old) !!!

### Run the job
22. ITT should run the job, starting at step 1.

### Update the data in tbl_pip_allsites
23. Run the insert_tbl_pip_allsites_structures.sql script to insert structures into the tbl_pip_allsites table.

24. Run the update_tbl_pip_allsites.sql script to update the information for all of the records in tbl_pip_allsites.

!!! Minor changes made here to specify data.parks sever correctly. It is important that these steps, and the entire Runbook, is completed in one day. This step calls to the legacy (one day old) copy of allsites on DWH and is dependent on the "old" PIP Allsites values being there to grab into tbl_pip_allsites for future management. It's also important that DWH/data.parks in general isn't refreshed concurrently with deployment as that imperils these last steps. If it happens accidentally though we can reinstate the old allsites, refresh again and restart the runbook so we have a fail-safe (noted by Dan below, and in the rollback section) OR repoint the last two queries to the backup copy of allsites for their joins !!! 


**If issues are encountered during the deployment of any script or the running of the job, spend some time understanding or fixing the issue and if necessary, go to rollback section.**

## OMP Smoke Test
25. OMP should perform a smoke test of their application and ensure that it is working as intended.

**If issues are encountered during the smoke test, spend some time understanding or fixing the issue and if necessary, go to rollback section.**

## Removal of existing jobs and database objects 
26. ITT must identify and remove any jobs, stored procedures, tables and views that are used in the PIP sync process that is being replaced.

!!! Need to confirm with Peter and ITT how this information would be best archived to limit confusion for the few who still may need to access Allsites via 009 and identify all the jobs in operation !!!


# Rollback
1. In the event that any unresolvable issue is encountered during the deployment process, ITT should perform a rollback in which the backup of the accessnewpip database, created in the first step, should be restored to the OMP production database.



