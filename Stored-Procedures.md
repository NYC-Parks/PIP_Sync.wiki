**usp_m_temp_tbl_ref_allsites** - This stored procedure extracts data from the vw_pip_compatible_inspected_sites view and transfers it to the tbl_temp_ref_allsites table using a merge transaction. This procedure flags records duplicates and applies logic to handle duplicate records that take precedence over others.

**usp_m_tbl_ref_allsites** - This stored procedure extracts data from the tbl_temp_ref_allsites table and transfers it to the tbl_ref_allsites table using a merge transaction (absent a delete). Records must have a unique, non-null Prop id values to be included in this step.

**usp_m_tbl_ref_allsites_nosync** - This stored procedure extracts duplicative data (on Prop id) data from the tbl_temp_ref_allsites table and transfers it to the tbl_ref_allsites_nosync table using a merge transaction. Records must have a non-unique, non-null Prop id values to be included in this step.

**usp_m_tbl_pip_allsites** - This stored procedure performs a merge transaction between the tbl_ref_allsites table and the tbl_pip_allsites table and inserts any records that may have inadvertently been deleted from tbl_pip_allsites.  