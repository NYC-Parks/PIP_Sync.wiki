# Reference Tables

**tbl_ref_allsites** - This table stores a subset of data from ParksGIS associated with unique sites that might qualify for the Park Inspection Program (PIP). This table is not managed by OMP, rather it functions as a source of record to be used elsewhere in their database.

**tbl_ref_allsites_nosync** - This table stores a subset of data from ParksGIS associated with duplicative sites that were excluded from tbl_ref_allsites. This table is not managed by OMP, rather it functions as a source of record to be used elsewhere in their database.

**tbl_temp_ref_allsites** - Due to limitations of views, this table stores all data from the vw_pip_sync view in addition to flags generated from error handling logic.

# Data Tables

**tbl_pip_allsites** - This table contains data, specific to a site for the purposes of the Park Inspection Program (PIP). This data is managed directly in the database by OMP.

# Audit Tables 

**tbl_ref_allsites_audit** - This table retains a copy of the previous values in tbl_ref_allsites for a given Prop ID. It is populated using the trg_fu_tbl_ref_allsites for update trigger. 

**tbl_pip_allsites_audit** - This table retains a copy of all new and previous values in tbl_pip_allsites for a given Prop ID. It is populated using the trg_fiud_tbl_pip_allsites for insert, update and delete trigger.


