## GIS Change Requests

## Automation between tbl_ref_allsites and tbl_pip_allsites 
All records between tbl_ref_allsites and tbl_pip_allsites are automatically synced using the usp_m_tbl_pip_allsites stored procedure and/or the trg_i_tbl_ref_allsites trigger. This sync ensures that records in the reference list of sites also have a corresponding record in the table maintained by OMP. The only exception to this rule is records with a sourcefc value equal to 'Structure'. OMP rates just a small subset of structures at NYC Parks, thus these records need to be added manually to the tbl_pip_allsites table.

## Auditing of tbl_pip_allsites
Any changes to the tbl_pip_allsites table are tracked in the corresponding audit table tbl_pip_allsites_audit. This workflow captures all history associated for a site and provides the means to easily restore prior values to a record in tbl_pip_allsites. Example: The rated value of the rated column for B001 is changed from 1 (rated) to 0 (not rated), the audit table receives the entire row of previous values, the type of action (insert, update or delete) along with the login name for the user that performed the action.

## Auditing of tbl_ref_allsites

## Records that don't sync
Sometimes records from GIS don't push information into the tbl_ref_allsites table from the vw_pip_sync view. 