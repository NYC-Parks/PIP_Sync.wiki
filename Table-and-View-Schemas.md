| table_name              | column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:------------------------|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| tbl_pip_allsites        | prop id               |                      |                  1 | no            | nvarchar(15)  |
| tbl_pip_allsites        | category              |                      |                  2 | yes           | nvarchar(128) |
| tbl_pip_allsites        | sub-category          |                      |                  3 | yes           | nvarchar(40)  |
| tbl_pip_allsites        | rated                 |                      |                  4 | no            | bit           |
| tbl_pip_allsites        | reason not rated      |                      |                  5 | yes           | nvarchar(128) |
| tbl_pip_allsites        | safety index          |                      |                  6 | yes           | smallint      |
| tbl_pip_allsites        | comfortstation        |                      |                  7 | yes           | smallint      |
| tbl_pip_allsites        | comments              |                      |                  8 | yes           | nvarchar(255) |
| tbl_pip_allsites        | created_date          |                      |                  9 | no            | datetime      |
| tbl_pip_allsites        | site category         |                      |                 10 | yes           | nvarchar(128) |
| tbl_pip_allsites        | rating category       |                      |                 11 | yes           | nvarchar(128) |

| table_name              | column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:------------------------|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| tbl_pip_allsites_audit  | pip_allsites_audit_id |                      |                  1 | no            | int           |
| tbl_pip_allsites_audit  | prop id               |                      |                  2 | no            | nvarchar(15)  |
| tbl_pip_allsites_audit  | category              |                      |                  3 | yes           | nvarchar(128) |
| tbl_pip_allsites_audit  | sub-category          |                      |                  4 | yes           | nvarchar(40)  |
| tbl_pip_allsites_audit  | rated                 |                      |                  5 | no            | bit           |
| tbl_pip_allsites_audit  | reason not rated      |                      |                  6 | yes           | nvarchar(128) |
| tbl_pip_allsites_audit  | safety index          |                      |                  7 | yes           | smallint      |
| tbl_pip_allsites_audit  | comfortstation        |                      |                  8 | yes           | smallint      |
| tbl_pip_allsites_audit  | comments              |                      |                  9 | yes           | nvarchar(255) |
| tbl_pip_allsites_audit  | created_date          |                      |                 10 | yes           | datetime      |
| tbl_pip_allsites_audit  | dml_verb              |                      |                 11 | yes           | nvarchar(1)   |
| tbl_pip_allsites_audit  | updated_date          |                      |                 12 | yes           | datetime      |
| tbl_pip_allsites_audit  | updated_user          |                      |                 13 | yes           | nvarchar(20)  |
| tbl_pip_allsites_audit  | site category         |                      |                 14 | yes           | nvarchar(128) |
| tbl_pip_allsites_audit  | rating category       |                      |                 15 | yes           | nvarchar(128) |


| table_name              | column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:------------------------|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| tbl_ref_allsites        | propnum               |                      |                  1 | yes           | nvarchar(25)  |
| tbl_ref_allsites        | prop id               |                      |                  2 | no            | nvarchar(15)  |
| tbl_ref_allsites        | boro                  |                      |                  3 | yes           | nvarchar(1)   |
| tbl_ref_allsites        | ampsdistrict          |                      |                  4 | yes           | nvarchar(25)  |
| tbl_ref_allsites        | prop name             |                      |                  5 | yes           | nvarchar(128) |
| tbl_ref_allsites        | site name             |                      |                  6 | yes           | nvarchar(100) |
| tbl_ref_allsites        | prop location         |                      |                  7 | yes           | nvarchar(128) |
| tbl_ref_allsites        | site location         |                      |                  8 | yes           | nvarchar(128) |
| tbl_ref_allsites        | jurisdiction          |                      |                  9 | yes           | nvarchar(25)  |
| tbl_ref_allsites        | typecategory          |                      |                 10 | yes           | nvarchar(100) |
| tbl_ref_allsites        | acres                 |                      |                 11 | yes           | real          |
| tbl_ref_allsites        | gisobjid              |                      |                 12 | yes           | int           |
| tbl_ref_allsites        | sourcefc              |                      |                 13 | no            | nvarchar(30)  |
| tbl_ref_allsites        | created_date          |                      |                 14 | yes           | datetime      |
| tbl_ref_allsites        | row_hash              |                      |                 15 | yes           | varbinary     |
| tbl_ref_allsites        | gis_deleted           |                      |                 16 | no            | bit           |
| tbl_ref_allsites        | shape                 |                      |                 17 | yes           | geometry      |
| tbl_ref_allsites_audit  | propnum               |                      |                  1 | yes           | nvarchar(25)  |
| tbl_ref_allsites_audit  | prop id               |                      |                  2 | no            | nvarchar(15)  |
| tbl_ref_allsites_audit  | boro                  |                      |                  3 | yes           | nvarchar(1)   |
| tbl_ref_allsites_audit  | ampsdistrict          |                      |                  4 | yes           | nvarchar(25)  |
| tbl_ref_allsites_audit  | prop name             |                      |                  5 | yes           | nvarchar(128) |
| tbl_ref_allsites_audit  | site name             |                      |                  6 | yes           | nvarchar(100) |
| tbl_ref_allsites_audit  | prop location         |                      |                  7 | yes           | nvarchar(128) |
| tbl_ref_allsites_audit  | site location         |                      |                  8 | yes           | nvarchar(128) |
| tbl_ref_allsites_audit  | jurisdiction          |                      |                  9 | yes           | nvarchar(25)  |
| tbl_ref_allsites_audit  | typecategory          |                      |                 10 | yes           | nvarchar(100) |
| tbl_ref_allsites_audit  | acres                 |                      |                 11 | yes           | real          |
| tbl_ref_allsites_audit  | gisobjid              |                      |                 12 | yes           | int           |
| tbl_ref_allsites_audit  | sourcefc              |                      |                 13 | no            | nvarchar(30)  |
| tbl_ref_allsites_audit  | shape                 |                      |                 14 | yes           | geometry      |
| tbl_ref_allsites_audit  | gis_deleted           |                      |                 15 | yes           | bit           |
| tbl_ref_allsites_audit  | created_date          |                      |                 16 | yes           | datetime      |

| table_name              | column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:------------------------|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| tbl_ref_allsites_nosync | propnum               |                      |                  1 | yes           | nvarchar(25)  |
| tbl_ref_allsites_nosync | prop id               |                      |                  2 | no            | nvarchar(15)  |
| tbl_ref_allsites_nosync | boro                  |                      |                  3 | yes           | nvarchar(1)   |
| tbl_ref_allsites_nosync | ampsdistrict          |                      |                  4 | yes           | nvarchar(25)  |
| tbl_ref_allsites_nosync | prop name             |                      |                  5 | yes           | nvarchar(128) |
| tbl_ref_allsites_nosync | site name             |                      |                  6 | yes           | nvarchar(100) |
| tbl_ref_allsites_nosync | prop location         |                      |                  7 | yes           | nvarchar(128) |
| tbl_ref_allsites_nosync | site location         |                      |                  8 | yes           | nvarchar(128) |
| tbl_ref_allsites_nosync | jurisdiction          |                      |                  9 | yes           | nvarchar(25)  |
| tbl_ref_allsites_nosync | typecategory          |                      |                 10 | yes           | nvarchar(100) |
| tbl_ref_allsites_nosync | acres                 |                      |                 11 | yes           | real          |
| tbl_ref_allsites_nosync | gisobjid              |                      |                 12 | yes           | int           |
| tbl_ref_allsites_nosync | sourcefc              |                      |                 13 | no            | nvarchar(30)  |
| tbl_ref_allsites_nosync | created_date          |                      |                 14 | yes           | datetime      |
| tbl_ref_allsites_nosync | sync_issue            |                      |                 15 | no            | nvarchar(500) |
| tbl_ref_allsites_nosync | row_hash              |                      |                 16 | yes           | varbinary     |

| table_name              | column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:------------------------|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| tbl_temp_ref_allsites   | propnum               |                      |                  1 | yes           | nvarchar(25)  |
| tbl_temp_ref_allsites   | prop id               |                      |                  2 | yes           | nvarchar(25)  |
| tbl_temp_ref_allsites   | boro                  |                      |                  3 | yes           | nvarchar(1)   |
| tbl_temp_ref_allsites   | ampsdistrict          |                      |                  4 | yes           | nvarchar(25)  |
| tbl_temp_ref_allsites   | prop name             |                      |                  5 | yes           | nvarchar(100) |
| tbl_temp_ref_allsites   | site name             |                      |                  6 | yes           | nvarchar(100) |
| tbl_temp_ref_allsites   | prop location         |                      |                  7 | yes           | nvarchar(100) |
| tbl_temp_ref_allsites   | site location         |                      |                  8 | yes           | nvarchar(100) |
| tbl_temp_ref_allsites   | jurisdiction          |                      |                  9 | yes           | nvarchar(25)  |
| tbl_temp_ref_allsites   | typecategory          |                      |                 10 | yes           | nvarchar(100) |
| tbl_temp_ref_allsites   | acres                 |                      |                 11 | yes           | real          |
| tbl_temp_ref_allsites   | gisobjid              |                      |                 12 | yes           | int           |
| tbl_temp_ref_allsites   | sourcefc              |                      |                 13 | no            | varchar(26)   |
| tbl_temp_ref_allsites   | shape                 |                      |                 14 | yes           | geometry      |
| tbl_temp_ref_allsites   | row_hash_origin       |                      |                 15 | yes           | varbinary     |
| tbl_temp_ref_allsites   | row_hash_dest         |                      |                 16 | yes           | varbinary     |
| tbl_temp_ref_allsites   | dupflag               |                      |                 17 | no            | int           |
| tbl_temp_ref_allsites   | syncflag              |                      |                 18 | no            | int           |
| tbl_temp_ref_allsites   | n_propid              |                      |                 19 | yes           | int           |