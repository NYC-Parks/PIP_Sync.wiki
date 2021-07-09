


# Deployment
## Preparing for changes
1. ITT to backup the accessnewpip database on the production OMP Server, including the jobs.


## Deploying the changes to the production OMP server

2. Run the ALLSITES.sql to alter the **EXISTING** Allsites view. This will delete/overwrite Allsites in PROD.
 
### Create the stored procedures

3. Run the usp_m_tbl_temp_ref_allsites.sql script to create the usp_m_tbl_temp_ref_allsites user-defined stored procedure. 

4. Run the usp_m_tbl_ref_allsites.sql script to create the usp_m_tbl_ref_allsites user-defined stored procedure.

5. Run the usp_m_tbl_ref_allsites_nosync.sql script to create the usp_m_tbl_ref_allsites_nosync user-defined stored procedure.

6. Run the usp_m_tbl_pip_allsites.sql script to create the usp_m_tbl_pip_allsites user-defined stored procedure.

### Create the triggers
7. Run the trg_fi_tbl_ref_allsites.sql script to create the trg_fi_tbl_ref_allsites user-defined for insert trigger.

8. Run the trg_fu_tbl_ref_allsites.sql script to create the trg_fu_tbl_ref_allsites user-defined for update trigger.

9. Run the trg_fiud_tbl_pip_allsites.sql script to create the trg_fiud_tbl_pip_allsites user-defined for insert, update and delete trigger.

### Create the job
10. Run the job_pipsync.sql script to create the job.
>- This step requires us to interact with the job file before implementation (per the notes below). A separate job for [SystemDB].[dbo].[TBL_PIP_SYNC] must also be created.
>- Please note that the @owner parameter of the job and the attached scheduled time need to be updated. Line 45 should also be commented out.
>- Ideally OMP can be sent an email to indicate if the job wasn't run successfully.


### Run the job manually
11. ITT should run the job, starting at step 1.

### Update the data in tbl_pip_allsites
12. Run the insert_tbl_pip_allsites_structures.sql script to insert structures into the tbl_pip_allsites table.

13. Run the update_tbl_pip_allsites.sql script to update the information for all of the records in tbl_pip_allsites.


**If issues are encountered during the deployment of any script or the running of the job, spend some time understanding or fixing the issue and if necessary, go to rollback section.**

## OMP Smoke Test
14. OMP should perform a smoke test of their application and ensure that it is working as intended.

**If issues are encountered during the smoke test, spend some time understanding or fixing the issue and if necessary, go to rollback section.**

## Removal of existing jobs and database objects 
15. ITT must identify and remove any jobs, stored procedures, tables and views that are used in the PIP sync process that is being replaced.




# Rollback
1. In the event that any unresolvable issue is encountered during the deployment process, ITT should perform a rollback in which the backup of the accessnewpip database, created in the first step, should be restored to the OMP production database.



