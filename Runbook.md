**reminder note that deployment must happen on same day so tables populate correctly MEF


# Deployment
## Preparing for changes
1. ITT to backup the accessnewpip database on the production OMP Server, including the jobs.

2. ITT to create the following linked servers on the production OMP Server. Linked servers should be created using alias to prevent changes to code in the event that the server DNS names change.
>- Create a linked server to the production GIS server with the alias GISDATA.
>- Create a linked server to the production data warehouse server with the alias DATAPARKS.

## Deploying the changes to the production OMP server
### Create the tables
4. Run the tbl_ref_temp_allsites.sql script to create the tbl_ref_temp_allsites table.

5. Run the tbl_ref_allsites.sql script to create the tbl_ref_allsites table.

6. Run the tbl_ref_allsites_audit.sql script to create the tbl_ref_allsites_audit table.

7. Run the tbl_ref_allsites_nosync.sql script to create the tbl_ref_allsites_nosync table.

8. Run the tbl_pip_allsites.sql script to create the tbl_pip_allsites table.

9. Run the tbl_pip_allsites_audit.sql script to create the tbl_pip_allsites_audit table.

### Create the functions
10. Run the fn_get_pipboro.sql script to create the function for getting the PIP formatted Borough.

11. Run the fn_get_pipdistrict.sql script to create the function for getting the PIP formatted District.

### Create or alter the views
12. Run the vw_pip_sync.sql to create the view **REQUIRED** for the process to work.
>- Please note that is a view that references data on the GISDATA server. If necessary, it could be moved to the ParksGIS Production server. If it were moved, the references to this view would need to be updated to include the linked server alias, database, schema and object name.

13. Run the ALLSITES.sql to alter the **EXISTING** allsites view.

### Create the stored procedures

14. Run the usp_m_tbl_temp_ref_allsites.sql script to create the usp_m_tbl_temp_ref_allsites user-defined stored procedure. 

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

### Run the job
22. ITT should run the job, starting at step 1.

### Update the data in tbl_pip_allsites
23. Run the insert_tbl_pip_allsites_structures.sql script to insert structures into the tbl_pip_allsites table.

24. Run the update_tbl_pip_allsites.sql script to update the information for all of the records in tbl_pip_allsites.

**If issues are encountered during the deployment of any script or the running of the job, spend some time understanding or fixing the issue and if necessary, go to rollback section.**

## OMP Smoke Test
25. OMP should perform a smoke test of their application and ensure that it is working as intended.

**If issues are encountered during the smoke test, spend some time understanding or fixing the issue and if necessary, go to rollback section.**

## Removal of existing jobs
26. ITT must identify and remove any jobs, stored procedures, tables and views that are used in the PIP sync process that is being replaced.

## Removal of unused database objects
27.

# Rollback
1. In the event that any unresolvable issue is encountered during the deployment process, ITT should perform a rollback in which the backup of the accessnewpip database, created in the first step, should be restored to the OMP production database.



