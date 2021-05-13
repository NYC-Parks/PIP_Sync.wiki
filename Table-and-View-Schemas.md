## tbl_pip_allsites
column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  1 | no            | nvarchar(15)  |
| category              |                      |                  2 | yes           | nvarchar(128) |
| sub-category          |                      |                  3 | yes           | nvarchar(40)  |
| rated                 |                      |                  4 | no            | bit           |
| reason not rated      |                      |                  5 | yes           | nvarchar(128) |
| safety index          |                      |                  6 | yes           | smallint      |
| comfortstation        |                      |                  7 | yes           | smallint      |
| comments              |                      |                  8 | yes           | nvarchar(255) |
| created_date          |                      |                  9 | no            | datetime      |
| site category         |                      |                 10 | yes           | nvarchar(128) |
| rating category       |                      |                 11 | yes           | nvarchar(128) |

## tbl_pip_allsites_audit
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| pip_allsites_audit_id |                      |                  1 | no            | int           |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | no            | nvarchar(15)  |
| category              |                      |                  3 | yes           | nvarchar(128) |
| sub-category          |                      |                  4 | yes           | nvarchar(40)  |
| rated                 |                      |                  5 | no            | bit           |
| reason not rated      |                      |                  6 | yes           | nvarchar(128) |
| safety index          |                      |                  7 | yes           | smallint      |
| comfortstation        |                      |                  8 | yes           | smallint      |
| comments              |                      |                  9 | yes           | nvarchar(255) |
| created_date          |                      |                 10 | yes           | datetime      |
| dml_verb              |                      |                 11 | yes           | nvarchar(1)   |
| updated_date          |                      |                 12 | yes           | datetime      |
| updated_user          |                      |                 13 | yes           | nvarchar(20)  |
| site category         |                      |                 14 | yes           | nvarchar(128) |
| rating category       |                      |                 15 | yes           | nvarchar(128) |

## tbl_ref_allsites
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| propnum               |                      |                  1 | yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | no            | nvarchar(15)  |
| boro                  |                      |                  3 | yes           | nvarchar(1)   |
| ampsdistrict          |                      |                  4 | yes           | nvarchar(25)  |
| prop name             |                      |                  5 | yes           | nvarchar(128) |
| site name             |                      |                  6 | yes           | nvarchar(100) |
| prop location         |                      |                  7 | yes           | nvarchar(128) |
| site location         |                      |                  8 | yes           | nvarchar(128) |
| jurisdiction          |                      |                  9 | yes           | nvarchar(25)  |
| typecategory          |                      |                 10 | yes           | nvarchar(100) |
| acres                 |                      |                 11 | yes           | real          |
| gisobjid              |                      |                 12 | yes           | int           |
| sourcefc              |                      |                 13 | no            | nvarchar(30)  |
| created_date          |                      |                 14 | yes           | datetime      |
| row_hash              |                      |                 15 | yes           | varbinary     |
| gis_deleted           |                      |                 16 | no            | bit           |
| shape                 |                      |                 17 | yes           | geometry      |

## tbl_ref_allsites_audit
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| propnum               |                      |                  1 | yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | no            | nvarchar(15)  |
| boro                  |                      |                  3 | yes           | nvarchar(1)   |
| ampsdistrict          |                      |                  4 | yes           | nvarchar(25)  |
| prop name             |                      |                  5 | yes           | nvarchar(128) |
| site name             |                      |                  6 | yes           | nvarchar(100) |
| prop location         |                      |                  7 | yes           | nvarchar(128) |
| site location         |                      |                  8 | yes           | nvarchar(128) |
| jurisdiction          |                      |                  9 | yes           | nvarchar(25)  |
| typecategory          |                      |                 10 | yes           | nvarchar(100) |
| acres                 |                      |                 11 | yes           | real          |
| gisobjid              |                      |                 12 | yes           | int           |
| sourcefc              |                      |                 13 | no            | nvarchar(30)  |
| shape                 |                      |                 14 | yes           | geometry      |
| gis_deleted           |                      |                 15 | yes           | bit           |
| created_date          |                      |                 16 | yes           | datetime      |

## tbl_ref_allsites_nosync
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| propnum               |                      |                  1 | yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | no            | nvarchar(15)  |
| boro                  |                      |                  3 | yes           | nvarchar(1)   |
| ampsdistrict          |                      |                  4 | yes           | nvarchar(25)  |
| prop name             |                      |                  5 | yes           | nvarchar(128) |
| site name             |                      |                  6 | yes           | nvarchar(100) |
| prop location         |                      |                  7 | yes           | nvarchar(128) |
| site location         |                      |                  8 | yes           | nvarchar(128) |
| jurisdiction          |                      |                  9 | yes           | nvarchar(25)  |
| typecategory          |                      |                 10 | yes           | nvarchar(100) |
| acres                 |                      |                 11 | yes           | real          |
| gisobjid              |                      |                 12 | yes           | int           |
| sourcefc              |                      |                 13 | no            | nvarchar(30)  |
| created_date          |                      |                 14 | yes           | datetime      |
| sync_issue            |                      |                 15 | no            | nvarchar(500) |
| row_hash              |                      |                 16 | yes           | varbinary     |

## tbl_temp_ref_allsites
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| propnum               |                      |                  1 | yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | yes           | nvarchar(25)  |
| boro                  |                      |                  3 | yes           | nvarchar(1)   |
| ampsdistrict          |                      |                  4 | yes           | nvarchar(25)  |
| prop name             |                      |                  5 | yes           | nvarchar(100) |
| site name             |                      |                  6 | yes           | nvarchar(100) |
| prop location         |                      |                  7 | yes           | nvarchar(100) |
| site location         |                      |                  8 | yes           | nvarchar(100) |
| jurisdiction          |                      |                  9 | yes           | nvarchar(25)  |
| typecategory          |                      |                 10 | yes           | nvarchar(100) |
| acres                 |                      |                 11 | yes           | real          |
| gisobjid              |                      |                 12 | yes           | int           |
| sourcefc              |                      |                 13 | no            | varchar(26)   |
| shape                 |                      |                 14 | yes           | geometry      |
| row_hash_origin       |                      |                 15 | yes           | varbinary     |
| row_hash_dest         |                      |                 16 | yes           | varbinary     |
| dupflag               |                      |                 17 | no            | int           |
| syncflag              |                      |                 18 | no            | int           |
| n_propid              |                      |                 19 | yes           | int           |