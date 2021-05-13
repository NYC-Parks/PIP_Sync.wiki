## tbl_pip_allsites
column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  1 | no            | nvarchar(15)  |
| category              |Property rating category for Parks Inspection Program                      |                  2 | yes           | nvarchar(128) |
| sub-category          |Property sub-category for Parks Inspection Program                      |                  3 | yes           | nvarchar(40)  |
| rated                 |Indicates whether a property is inspected by the Parks Inspection Program                      |                  4 | no            | bit           |
| reason not rated      |Comment that adds context to the "All Sites" table Rated field                      |                  5 | yes           | nvarchar(128) |
| safety index          |Number of inspectors assigned to inspection |                  6 | yes           | smallint      |
| comfortstation        |Comfort Station located at the property                      |                  7 | yes           | smallint      |
| comments              |General notes associated with the property to assist park inspectors and analysts                      |                  8 | yes           | nvarchar(255) |
| created_date          |The date on which the record was created in tbl_pip_allsites                       |                  9 | no            | datetime      |
| site category         |                      |                 10 | yes           | nvarchar(128) |
| rating category       |                      |                 11 | yes           | nvarchar(128) |

## tbl_pip_allsites_audit
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| pip_allsites_audit_id |                      |                  1 | no            | int           |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | no            | nvarchar(15)  |
| category              |Property rating category for Parks Inspection Program                      |                  3 | yes           | nvarchar(128) |
| sub-category          |Property sub-category for Parks Inspection Program                      |                  4 | yes           | nvarchar(40)  |
| rated                 |Indicates whether a property is inspected by the Parks Inspection Program                      |                  5 | no            | bit           |
| reason not rated      |Comment that adds context to the "All Sites" table Rated field                      |                  6 | yes           | nvarchar(128) |
| safety index          |Number of inspectors assigned to inspection |                  7 | yes           | smallint      |
| comfortstation        |Comfort Station located at the property                      |                  8 | yes           | smallint      |
| comments              |General notes associated with the property to assist park inspectors and analysts                      |                  9 | yes           | nvarchar(255) |
| created_date          |The date on which the record was created in tbl_pip_allsites                      |                 10 | yes           | datetime      |
| dml_verb              |An indicator of the type of transaction that wrote the record to the table (i = insert, u = update, d = delete)                      |                 11 | yes           | nvarchar(1)   |
| updated_date          |The date on which the record was added to the table                      |                 12 | yes           | datetime      |
| updated_user          |The username that updated the record                      |                 13 | yes           | nvarchar(20)  |
| site category         |                      |                 14 | yes           | nvarchar(128) |
| rating category       |                      |                 15 | yes           | nvarchar(128) |

## tbl_ref_allsites
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| propnum               |Unique identification number for each park property.                      |                  1 | yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | no            | nvarchar(15)  |
| boro                  |Borough in which property is located                      |                  3 | yes           | nvarchar(1)   |
| ampsdistrict          |Maintenance district                      |                  4 | yes           | nvarchar(25)  |
| prop name             |Name of park property                      |                  5 | yes           | nvarchar(128) |
| site name             |Name of park property or portion of a property                      |                  6 | yes           | nvarchar(100) |
| prop location         |Description of park property location                      |                  7 | yes           | nvarchar(128) |
| site location         |Description of park property or portion of property location                      |                  8 | yes           | nvarchar(128) |
| jurisdiction          |Agency/Agencies with jurisdiction at property                      |                  9 | yes           | nvarchar(25)  |
| typecategory          |                      |                 10 | yes           | nvarchar(100) |
| acres                 |Acres of property                      |                 11 | yes           | real          |
| gisobjid              |                      |                 12 | yes           | int           |
| sourcefc              |The source GIS feature class of the record                      |                 13 | no            | nvarchar(30)  |
| created_date          |                      |                 14 | yes           | datetime      |
| row_hash              |The SHA_256 hash of column values that functions as the record signature                      |                 15 | yes           | varbinary     |
| gis_deleted           |A flag indicating whether the record was deleted from the source GIS feature class                      |                 16 | no            | bit           |
| shape                 |The geometry of the record (if applicable)                      |                 17 | yes           | geometry      |

## tbl_ref_allsites_audit
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| propnum               |Unique identification number for each park property.                      |                  1 | yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | no            | nvarchar(15)  |
| boro                  |Borough in which property is located                      |                  3 | yes           | nvarchar(1)   |
| ampsdistrict          |Maintenance district                      |                  4 | yes           | nvarchar(25)  |
| prop name             |Name of park property                      |                  5 | yes           | nvarchar(128) |
| site name             |Name of park property or portion of a property                      |                  6 | yes           | nvarchar(100) |
| prop location         |Description of park property location                      |                  7 | yes           | nvarchar(128) |
| site location         |Description of park property or portion of property location                      |                  8 | yes           | nvarchar(128) |
| jurisdiction          |Agency/Agencies with jurisdiction at property                      |                  9 | yes           | nvarchar(25)  |
| typecategory          |                      |                 10 | yes           | nvarchar(100) |
| acres                 |Acres of property                      |                 11 | yes           | real          |
| gisobjid              |                      |                 12 | yes           | int           |
| sourcefc              |The source GIS feature class of the record                      |                 13 | no            | nvarchar(30)  |
| shape                 |The geometry of the record (if applicable)                      |                 14 | yes           | geometry      |
| gis_deleted           |A flag indicating whether the record was deleted from the source GIS feature class                      |                 15 | yes           | bit           |
| created_date          |                      |                 16 | yes           | datetime      |

## tbl_ref_allsites_nosync
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| propnum               |Unique identification number for each park property.                      |                  1 | yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | no            | nvarchar(15)  |
| boro                  |Borough in which property is located                      |                  3 | yes           | nvarchar(1)   |
| ampsdistrict          |Maintenance district                      |                  4 | yes           | nvarchar(25)  |
| prop name             |Name of park property                      |                  5 | yes           | nvarchar(128) |
| site name             |Name of park property or portion of a property                      |                  6 | yes           | nvarchar(100) |
| prop location         |Description of park property location                      |                  7 | yes           | nvarchar(128) |
| site location         |Description of park property or portion of property location                      |                  8 | yes           | nvarchar(128) |
| jurisdiction          |Agency/Agencies with jurisdiction at property                      |                  9 | yes           | nvarchar(25)  |
| typecategory          |                      |                 10 | yes           | nvarchar(100) |
| acres                 |Acres of property                      |                 11 | yes           | real          |
| gisobjid              |                      |                 12 | yes           | int           |
| sourcefc              |The source GIS feature class of the record                        |                 13 | no            | nvarchar(30)  |
| created_date          |                      |                 14 | yes           | datetime      |
| sync_issue            |                      |                 15 | no            | nvarchar(500) |
| row_hash              |The SHA_256 hash of column values that functions as the record signature                       |                 16 | yes           | varbinary     |

## tbl_temp_ref_allsites
| column_name           | column_description   |   ordinal_position | is_nullable   | data_type     |
|:----------------------|:---------------------|-------------------:|:--------------|:--------------|
| propnum               |Unique identification number for each park property.                      |                  1 | yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.                      |                  2 | yes           | nvarchar(25)  |
| boro                  |Borough in which property is located                      |                  3 | yes           | nvarchar(1)   |
| ampsdistrict          |Maintenance district                      |                  4 | yes           | nvarchar(25)  |
| prop name             |Name of park property                      |                  5 | yes           | nvarchar(100) |
| site name             |Name of park property or portion of a property                      |                  6 | yes           | nvarchar(100) |
| prop location         |Description of park property location                      |                  7 | yes           | nvarchar(100) |
| site location         |Description of park property or portion of property location                      |                  8 | yes           | nvarchar(100) |
| jurisdiction          |Agency/Agencies with jurisdiction at property                      |                  9 | yes           | nvarchar(25)  |
| typecategory          |                      |                 10 | yes           | nvarchar(100) |
| acres                 |Acres of property                      |                 11 | yes           | real          |
| gisobjid              |                      |                 12 | yes           | int           |
| sourcefc              |The source GIS feature class of the record                      |                 13 | no            | varchar(26)   |
| shape                 |The geometry of the record (if applicable)                      |                 14 | yes           | geometry      |
| row_hash_origin       |The SHA_256 hash of column values that functions as the record signature from the origin data                      |                 15 | yes           | varbinary     |
| row_hash_dest         |The SHA_256 hash of column values that functions as the record signature                       |                 16 | yes           | varbinary     |
| dupflag               |                      |                 17 | no            | int           |
| syncflag              |                      |                 18 | no            | int           |
| n_propid              |                      |                 19 | yes           | int           |