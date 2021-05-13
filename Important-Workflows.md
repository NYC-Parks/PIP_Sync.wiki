## GIS Change Requests
The current process for requesting a new site in any of the required GIS source tables will remain the same. OMP will submit a GIS change request and specify the geometry and attributes required to sync a record between the GIS and PIP systems. 

## Automation between tbl_ref_allsites and tbl_pip_allsites 
All records between tbl_ref_allsites and tbl_pip_allsites are automatically synced using the usp_m_tbl_pip_allsites stored procedure and/or the trg_i_tbl_ref_allsites trigger. This sync ensures that records in the reference list of sites also have a corresponding record in the table maintained by OMP. The only exception to this rule is records with a sourcefc value equal to 'Structure'. OMP rates just a small subset of structures at NYC Parks, thus these records need to be added manually to the tbl_pip_allsites table.

## Auditing of tbl_pip_allsites
Any changes to the tbl_pip_allsites table are tracked in the corresponding audit table tbl_pip_allsites_audit. This workflow captures all history associated for a site (Prop ID) and provides the means to easily restore prior values to a record in tbl_pip_allsites. Example: The rated value of the rated column for B001 is changed from 1 (rated) to 0 (not rated), the audit table receives the entire row of previous values, the type of action (insert, update or delete) along with the login name for the user that performed the action.

## Auditing of tbl_ref_allsites
Any updates made to records in the tbl_ref_allsites table tracked in the corresponding audit table tbl_ref_allsites_audit. This workflow captures the previous rows values for a site (Prop ID) where an update has been performed. The changes tracked include a change in any value of any column or tabular data or a change in the geometry. The main purpose of this table is to provide OMP with the ability to understand upstream impacts in the event that something important is changed or to help understand other workflows that might need to be developed in the future.

## Records that don't sync
Sometimes records from GIS don't push information into the tbl_ref_allsites table from the vw_pip_sync view. 