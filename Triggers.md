**trg_fi_tbl_ref_allsites** - This for insert trigger is fired when a record is inserted into the tbl_ref_allsites table. A corresponding record (using [Prop ID] as the key) is inserted into the tbl_pip_allsites table with a default rated value of 0. The only exception to this rule is records with a sourcefc value equal to 'Structure', which must be added manually to the tbl_pip_allsites table.

**trg_fu_tbl_ref_allsites** - This for update trigger is fired when a record is updated in the tbl_pip_allsites table. For each updated row, the previous values of that row are inserted into the tbl_pip_allsites_audit table.

**trg_fiud_tbl_pip_allsites** -