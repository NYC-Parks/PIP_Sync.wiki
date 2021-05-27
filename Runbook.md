## Preparing for changes
1. ITT to backup the accessnewpip database on the production OMP Server, including the jobs.

2. ITT to create the following linked servers on the production OMP Server. Linked servers should be created using alias to prevent changes to code in the event that the server DNS names change.
- Create a linked server to the production GIS server with the alias GISDATA.
- Create a linked server to the production data warehouse server with the alias DATAPARKS.

## Deploying the changes to the production OMP server
### Create the tables
4. Run the tbl_ref_temp_allsites.sql script to create the tbl_ref_temp_allsites table.

5. Run the tbl_ref_allsites.sql script to create the tbl_ref_allsites table.

6. Run the tbl_ref_allsites_audit.sql script to create the tbl_ref_allsites_audit table.

7. Run the tbl_ref_allsites_nosync.sql script to create the tbl_ref_allsites_nosync table.

8. Run the tbl_pip_allsites.sql script to create the tbl_pip_allsites table.

9. Run the tbl_pip_allsites_audit.sql script to create the tbl_pip_allsites table.

### Create the functions
10. Run the fn_get_pipboro.sql script to create the function for getting the PIP formatted Borough.

11. Run the fn_get_pipdistrict.sql script to create the function for getting the PIP formatted District.
