## tbl_pip_allsites
column_name           | column_description   |is_nullable   | data_type     |
|:--------------------|:---------------------|:-------------|:--------------|
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.|no            | nvarchar(15)  |
| category              |Property rating category for Parks Inspection Program| yes           | nvarchar(128) |
| sub-category          |Property sub-category for Parks Inspection Program| yes           | nvarchar(40)  |
| rated                 |Indicates whether a property is inspected by the Parks Inspection Program| no            | bit           |
| reason not rated      |Comment that adds context to the "All Sites" table Rated field| yes           | nvarchar(128) |
| safety index          |Number of inspectors assigned to inspection| yes           | smallint      |
| comfortstation        |Comfort Station located at the property| yes           | smallint      |
| comments              |General notes associated with the property to assist park inspectors and analysts| yes           | nvarchar(255) |
| created_date          |The date on which the record was first inserted into the tbl_pip_allsites table| no            | datetime      |
| site category         |For records with sourcefc = 'property', the type of the property based on on use according to the Planning and Development Division of the New York City Department of Parks and Recreation otherwise the value is assigned by OMP| yes           | nvarchar(128) |
| rating category       |The ratings standard applied to site for the Parks Inspection Program (PIP)| yes           | nvarchar(128) |

## tbl_pip_allsites_audit
| column_name           | column_description   |is_nullable   | data_type     |
|:----------------------|:---------------------|:-------------|:--------------|
| pip_allsites_audit_id |The auto-generated unique integer identifier for a record| no            | int           |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added.| no            | nvarchar(15)  |
| category              |Property rating category for Parks Inspection Program| yes           | nvarchar(128) |
| sub-category          |Property sub-category for Parks Inspection Program| yes           | nvarchar(40)  |
| rated                 |Indicates whether a property is inspected by the Parks Inspection Program| no            | bit           |
| reason not rated      |Comment that adds context to the "All Sites" table Rated field| yes           | nvarchar(128) |
| safety index          |Number of inspectors assigned to inspection| yes           | smallint      |
| comfortstation        |Comfort Station located at the property| yes           | smallint      |
| comments              |General notes associated with the property to assist park inspectors and analysts| yes           | nvarchar(255) |
| created_date          |The date on which the record was first inserted into the tbl_pip_allsites table| yes           | datetime      |
| dml_verb              |An indicator of the type of transaction that wrote the record to the table (i = insert, u = update, d = delete)| yes           | nvarchar(1)   |
| updated_date          |The date on which the record was added to the table| yes           | datetime      |
| updated_user          |The username that updated the record| yes           | nvarchar(20)  |
| site category         |For records with sourcefc = 'property', the type of the property based on on use according to the Planning and Development Division of the New York City Department of Parks and Recreation otherwise the value is assigned by OMP| yes           | nvarchar(128) |
| rating category       |The ratings standard applied to site for the Parks Inspection Program (PIP| yes           | nvarchar(128) |

## tbl_ref_allsites
| column_name           | column_description   |is_nullable   | data_type     |
|:----------------------|:---------------------|:-------------|:--------------|
| propnum               |Unique identification number for each park property| yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added| no            | nvarchar(15)  |
| boro                  |Borough in which property is located| yes           | nvarchar(1)   |
| ampsdistrict          |NYC Parks Maintenance district| yes           | nvarchar(25)  |
| prop name             |Name of park property| yes           | nvarchar(128) |
| site name             |Name of park property or portion of a property| yes           | nvarchar(100) |
| prop location         |Description of park property location| yes           | nvarchar(128) |
| site location         |Description of park property or portion of property location| yes           | nvarchar(128) |
| jurisdiction          |Agency/Agencies with jurisdiction at property| yes           | nvarchar(25)  |
| typecategory          |Describes the type of the property according to the Planning and Development Division of the New York City Department of Parks and Recreation| yes           | nvarchar(100) |
| acres                 |Acres of property| yes           | real          |
| gisobjid              |The unique identifier assigned to a record in GIS when it is synced with AMPS| yes           | int           |
| sourcefc              |The source GIS feature class of the record| no            | nvarchar(30)  |
| created_date          |The date on which the record was first inserted into the tbl_ref_allsites table| yes           | datetime      |
| row_hash              |The SHA_256 hash of column values that functions as the record signature| yes           | varbinary     |
| gis_deleted           |A flag indicating whether the record was deleted from the source GIS feature class| no            | bit           |
| shape                 |The geometry of the record (if applicable)| yes           | geometry      |

## tbl_ref_allsites_audit
| column_name           | column_description   |is_nullable   | data_type     |
|:----------------------|:---------------------|:-------------|:--------------|
| propnum               |Unique identification number for each park property| yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added| no            | nvarchar(15)  |
| boro                  |Borough in which property is located| yes           | nvarchar(1)   |
| ampsdistrict          |NYC ParksMaintenance district| yes           | nvarchar(25)  |
| prop name             |Name of park property| yes           | nvarchar(128) |
| site name             |Name of park property or portion of a property| yes           | nvarchar(100) |
| prop location         |Description of park property location| yes           | nvarchar(128) |
| site location         |Description of park property or portion of property location| yes           | nvarchar(128) |
| jurisdiction          |Agency/Agencies with jurisdiction at property| yes           | nvarchar(25)  |
| typecategory          |Describes the type of the property according to the Planning and Development Division of the New York City Department of Parks and Recreation| yes           | nvarchar(100) |
| acres                 |Acres of property| yes           | real          |
| gisobjid              |The unique identifier assigned to a record in GIS when it is synced with AMPS| yes           | int           |
| sourcefc              |The source GIS feature class of the record| no            | nvarchar(30)  |
| shape                 |The geometry of the record (if applicable)| yes           | geometry      |
| gis_deleted           |A flag indicating whether the record was deleted from the source GIS feature class| yes           | bit           |
| created_date          |The date on which the record was first inserted into the tbl_ref_allsites table| yes           | datetime      |

## tbl_ref_allsites_nosync
| column_name           | column_description   | is_nullable   | data_type     |
|:----------------------|:---------------------|:--------------|:--------------|
| propnum               |Unique identification number for each park property| yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added| no            | nvarchar(15)  |
| boro                  |Borough in which property is located| yes           | nvarchar(1)   |
| ampsdistrict          |NYC Parks Maintenance district| yes           | nvarchar(25)  |
| prop name             |Name of park property| yes           | nvarchar(128) |
| site name             |Name of park property or portion of a property| yes           | nvarchar(100) |
| prop location         |Description of park property location| yes           | nvarchar(128) |
| site location         |Description of park property or portion of property location| yes           | nvarchar(128) |
| jurisdiction          |Agency/Agencies with jurisdiction at property| yes           | nvarchar(25)  |
| typecategory          |Describes the type of the property according to the Planning and Development Division of the New York City Department of Parks and Recreation| yes           | nvarchar(100) |
| acres                 |Acres of property| yes           | real          |
| gisobjid              |The unique identifier assigned to a record in GIS when it is synced with AMPS| yes           | int           |
| sourcefc              |The source GIS feature class of the record| no            | nvarchar(30)  |
| created_date          |The date on which the record was first inserted into the tbl_ref_allsites_nosync table| yes           | datetime      |
| sync_issue            |A verbal description (generated by logic in sp_m_tbl_ref_allsites_nosync) that indicates why a record was not synced between the PIP and GIS systems| no            | nvarchar(500) |
| row_hash              |The SHA_256 hash of column values that functions as the record signature| yes           | varbinary     |

## tbl_temp_ref_allsites
| column_name           | column_description   | is_nullable   | data_type     |
|:----------------------|:---------------------|:--------------|:--------------|
| propnum               |Unique identification number for each park property| yes           | nvarchar(25)  |
| prop id               |Unique identification number for a property or portion of a property. In some cases – a standalone, smaller park for example – this number will be equivalent to the PropNum (see "All Sites" table). In other cases – a zone, playground or other site within a larger park – an additional designation of letters and/or numbers will be added| yes           | nvarchar(25)  |
| boro                  |Borough in which property is located| yes           | nvarchar(1)   |
| ampsdistrict          |NYC Parks Maintenance district| yes           | nvarchar(25)  |
| prop name             |Name of park property| yes           | nvarchar(100) |
| site name             |Name of park property or portion of a property| yes           | nvarchar(100) |
| prop location         |Description of park property location| yes           | nvarchar(100) |
| site location         |Description of park property or portion of property location| yes           | nvarchar(100) |
| jurisdiction          |Agency/Agencies with jurisdiction at property| yes           | nvarchar(25)  |
| typecategory          |Describes the type of the property according to the Planning and Development Division of the New York City Department of Parks and Recreation| yes           | nvarchar(100) |
| acres                 |Acres of property| yes           | real          |
| gisobjid              |The unique identifier assigned to a record in GIS when it is synced with AMPS| yes           | int           |
| sourcefc              |The source GIS feature class of the record| no            | varchar(26)   |
| shape                 |The geometry of the record (if applicable)| yes           | geometry      |
| row_hash_origin       |The SHA_256 hash of column values that functions as the record signature from the origin data| yes           | varbinary     |
| row_hash_dest         |The SHA_256 hash of column values that functions as the record signature| yes           | varbinary     |
| dupflag               |An indicator of how duplicate records will be handled during the sync process. A value of 0 indicates that the prop id of the record is unique within and between the source GIS feature classes. A value 1 indicates that the record is duplicated between two source GIS feature classes, the sync flag should also be consulted for records. A value 2 indicates that the record is at a minimum a triplicate and may be duplicated within the same source GIS feature classes and/or between two or more source GIS feature classes, these records will always end up in the tbl_ref_allsites_nosync table.| no            | int           |
| syncflag              |An indicator of which record to sync in the event that a duplicate exists. If a duplicate prop id exist between property_evw and restrictivedeclarationsite_evw then the record with the sourcefc = 'property' is assigned a value of 1. If a duplicate prop id exists between structure_evw and property_evw, zone_evw, playground_evw or greenstreet_evw then the records with a sourcefc in('property', 'zone', 'playground', 'greenstreet' are assigned a value of 1. All other records are assigned a value of 0.| no            | int           |
| n_propid              |A count of the number of times that a prop id after performing a union of all the source GIS feature classes| yes           | int           |

## vw_pip_sync
| table_name   | column_name          | column_description   | is_nullable   | data_type     |
|:-------------|:---------------------|:---------------------|:--------------|:--------------|
| vw_pip_sync  | objectid             |                      | yes           | bigint        |
| vw_pip_sync  | propnum              |                      | yes           | nvarchar(25)  |
| vw_pip_sync  | prop id              |                      | yes           | nvarchar(25)  |
| vw_pip_sync  | boro                 |                      | yes           | nvarchar(1)   |
| vw_pip_sync  | ampsdistrict         |                      | yes           | nvarchar(25)  |
| vw_pip_sync  | prop name            |                      | yes           | nvarchar(100) |
| vw_pip_sync  | site name            |                      | yes           | nvarchar(100) |
| vw_pip_sync  | prop location        |                      | yes           | nvarchar(100) |
| vw_pip_sync  | site location        |                      | yes           | nvarchar(100) |
| vw_pip_sync  | jurisdiction         |                      | yes           | nvarchar(25)  |
| vw_pip_sync  | typecategory         |                      | yes           | nvarchar(100) |
| vw_pip_sync  | acres                |                      | yes           | real          |
| vw_pip_sync  | gisobjid             |                      | yes           | int           |
| vw_pip_sync  | sourcefc             |                      | no            | varchar(26)   |
| vw_pip_sync  | featurestatus        |                      | yes           | nvarchar(20)  |
| vw_pip_sync  | shape                |                      | yes           | geometry      |
| vw_pip_sync  | row_hash             |                      | yes           | varbinary     |
| vw_pip_sync  | n_propid             |                      | yes           | int           |
| vw_pip_sync  | n_propid_within      |                      | yes           | int           |

## allsites
| column_name           | column_description   | is_nullable   | data_type     |
|:----------------------|:---------------------|:--------------|:--------------|
| ALLSITES     | objectid             |                      | yes           | bigint        |
| ALLSITES     | propnum              |                      | yes           | nvarchar(25)  |
| ALLSITES     | prop id              |                      | no            | nvarchar(15)  |
| ALLSITES     | boro                 |                      | yes           | nvarchar(1)   |
| ALLSITES     | district             |                      | yes           | nvarchar(25)  |
| ALLSITES     | ampsdistrict         |                      | yes           | nvarchar(25)  |
| ALLSITES     | prop name            |                      | yes           | nvarchar(128) |
| ALLSITES     | site name            |                      | yes           | nvarchar(100) |
| ALLSITES     | prop location        |                      | yes           | nvarchar(128) |
| ALLSITES     | site location        |                      | yes           | nvarchar(128) |
| ALLSITES     | acres                |                      | yes           | real          |
| ALLSITES     | category             |                      | yes           | nvarchar(128) |
| ALLSITES     | sub-category         |                      | yes           | nvarchar(40)  |
| ALLSITES     | comments             |                      | yes           | nvarchar(255) |
| ALLSITES     | rated                |                      | yes           | bit           |
| ALLSITES     | reason not rated     |                      | yes           | nvarchar(128) |
| ALLSITES     | sub-properties rated |                      | yes           | smallint      |
| ALLSITES     | sub-property         |                      | yes           | bit           |
| ALLSITES     | site category        |                      | yes           | nvarchar(128) |
| ALLSITES     | rating category      |                      | yes           | nvarchar(128) |
| ALLSITES     | gsgroupproject       |                      | yes           | nvarchar(24)  |
| ALLSITES     | lastinspection       |                      | yes           | int           |
| ALLSITES     | lastinspectdate      |                      | yes           | smalldatetime |
| ALLSITES     | lastinspectedseason  |                      | yes           | nvarchar(10)  |
| ALLSITES     | lastinspectedround   |                      | yes           | tinyint       |
| ALLSITES     | lastinspectyear      |                      | yes           | int           |
| ALLSITES     | sort                 |                      | yes           | int           |
| ALLSITES     | safety index         |                      | yes           | smallint      |
| ALLSITES     | map # (hagstrom)     |                      | yes           | smallint      |
| ALLSITES     | map grid (hagstrom)  |                      | yes           | nvarchar(128) |
| ALLSITES     | council district     |                      | yes           | nvarchar(50)  |
| ALLSITES     | zipcode              |                      | yes           | nvarchar(110) |
| ALLSITES     | pipzipcode           |                      | yes           | nvarchar(128) |
| ALLSITES     | communityboard       |                      | yes           | nvarchar(50)  |
| ALLSITES     | typecategory         |                      | yes           | nvarchar(100) |
| ALLSITES     | jurisdiction         |                      | yes           | nvarchar(25)  |
| ALLSITES     | nysassembly          |                      | yes           | nvarchar(50)  |
| ALLSITES     | nyssenate            |                      | yes           | nvarchar(50)  |
| ALLSITES     | uscongress           |                      | yes           | nvarchar(50)  |
| ALLSITES     | precinct             |                      | yes           | int           |
| ALLSITES     | comfortstation       |                      | yes           | smallint      |
| ALLSITES     | cscount              |                      | yes           | int           |
| ALLSITES     | pip_prop_id          |                      | yes           | nvarchar(15)  |
| ALLSITES     | pipcreated           |                      | yes           | datetime      |
| ALLSITES     | giscreated           |                      | yes           | datetime      |
| ALLSITES     | gis_retired          |                      | yes           | nvarchar(5)   |
| ALLSITES     | gisdistrict          |                      | yes           | nvarchar(25)  |
| ALLSITES     | permitdistrict       |                      | yes           | nvarchar(25)  |
| ALLSITES     | gisboro              |                      | yes           | nvarchar(15)  |
| ALLSITES     | gis site location    |                      | yes           | nvarchar(100) |
| ALLSITES     | sourcefc             |                      | no            | nvarchar(30)  |
| ALLSITES     | gisobjid             |                      | yes           | int           |
| ALLSITES     | shape                |                      | yes           | geometry      |