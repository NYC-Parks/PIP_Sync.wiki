Below is a translation of the GIS feature classes (or tables with geographic information) and the corresponding columns that are utilized to create the vw_pip_sync view. The source to destination column mapping is extremely important for purposes of transparency as well as to understand the propagation of changes between the GIS and PIP systems.

### property_evw:

|Destination Column|Source Column|Source Table|Join|Method|
|------------------|-------------|------------|----|------|
|PropNum|gispropnum|property_evw|||
|Prop ID|gispropnum|property_evw|||
|Boro|department|property_evw||dbo.fn_getpipboro(department)|
|AMPSDistrict|department|property_evw||dbo.fn_getpipdistrict(department)|
|Prop Name|signname|property_evw|||
|Site Name|signname|property_evw|||
|Prop Location|location|property_evw|||
|Site Location|location|property_evw|||
|Acres|acres|property_evw||round(acres, 3)|
|Jurisdiction|jurisdiction|property_evw|||
|TypeCategory|typecategory|property_evw|||
|FeatureStatus|featurestatus|property_evw|||
|sourcefc||||'Property' as sourcefc||
|GISOBJID|gisobjid|property_evw|||
|Shape|shape|property_evw|||

### playground_evw:
|Destination Column|Source Column|Source Table|Join|Method|
|------------------|-------------|------------|----|------|
|PropNum|parentid|playground_evw|||
|Prop ID|omppropid|playground_evw|||
|Boro|department|playground_evw||dbo.fn_getpipboro(department)|
|AMPSDistrict|department|playground_evw||dbo.fn_getpipdistrict(department)|
|Prop Name|signname|property_evw|playground_evw as l left join property_evw as r on l.parentid = r.gispropnum|isnull([prop name], signname)|
|Site Name|signname|playground_evw|||
|Prop Location|location|property_evw|playground_evw as l left join property_evw as r on l.parentid = r.gispropnum|isnull([prop location], location)|
|Site Location|location|playground_evw|||
|Acres|acres|playground_evw||round(acres, 3)|
|Jurisdiction|jurisdiction|playground_evw|||
|TypeCategory||||cast(null as nvarchar(100)) as typecategory|
|FeatureStatus|featurestatus|playground_evw|||
|sourcefc||||'Playground' as sourcefc||
|GISOBJID|gisobjid|playground_evw|||
|Shape|shape|playground_evw|||

### greenstreet_evw:
|Destination Column|Source Column|Source Table|Join|Method|
|------------------|-------------|------------|----|------|
|PropNum|omppropid|greenstreet_evw|||
|Prop ID|omppropid|greenstreet_evw|||
|Boro|department|greenstreet_evw||dbo.fn_getpipboro(department)|
|AMPSDistrict|department|greenstreet_evw||dbo.fn_getpipdistrict(department)|
|Prop Name|sitename|greenstreet_evw|||
|Site Name|sitename|greenstreet_evw|||
|Prop Location|location|greenstreet_evw|||
|Site Location|location|greenstreet_evw|||
|Acres|acres|greenstreet_evw||round(acres, 3)|
|Jurisdiction|jurisdiction|greenstreet_evw|||
|TypeCategory||||cast(null as nvarchar(100)) as typecategory|
|FeatureStatus|featurestatus|greenstreet_evw|||
|sourcefc||||'Greenstreet' as sourcefc||
|GISOBJID|gisobjid|greenstreet_evw|||
|Shape|shape|greenstreet_evw|||

### zone_evw:
|Destination Column|Source Column|Source Table|Join|Method|
|------------------|-------------|------------|----|------|
|PropNum|parentid|zone_evw|||
|Prop ID|omppropid|zone_evw|||
|Boro|department|zone_evw||dbo.fn_getpipboro(department)|
|AMPSDistrict|department|zone_evw||dbo.fn_getpipdistrict(department)|
|Prop Name|signname|property_evw|zone_evw as l left join property_evw as r on l.parentid = r.gispropnum|isnull([prop name], signname)|
|Site Name|signname|zone_evw|||
|Prop Location|location|property_evw|zone_evw as l left join property_evw as r on l.parentid = r.gispropnum|isnull([prop location], location)|
|Site Location|location|zone_evw|||
|Acres|acres|zone_evw||round(acres, 3)|
|Jurisdiction|jurisdiction|zone_evw|||
|TypeCategory||||cast(null as nvarchar(100)) as typecategory|
|FeatureStatus|featurestatus|zone_evw|||
|sourcefc||||'Playground' as sourcefc||
|GISOBJID|gisobjid|zone_evw|||
|Shape|shape|zone_evw|||

### golfcourse_evw:
|Destination Column|Source Column|Source Table|Join|Method|
|------------------|-------------|------------|----|------|
|PropNum|gispropnum|golfcourse_evw|||
|Prop ID|omppropid|golfcourse_evw|||
|Boro|department|golfcourse_evw||dbo.fn_getpipboro(department)|
|AMPSDistrict|department|golfcourse_evw||dbo.fn_getpipdistrict(department)|
|Prop Name|signname|property_evw|golfcourse_evw as l left join property_evw as r on l.gispropnum = r.gispropnum and l.omppropid != l.gispropnum|isnull([prop name], signname)|
|Site Name|name|golfcourse_evw|||
|Prop Location|location|property_evw|golfcourse_evw as l left join property_evw as r on l.gispropnum = r.gispropnum and l.omppropid != l.gispropnum|
|Site Location|location|golfcourse_evw|||
|Acres|acres|golfcourse_evw||round(acres, 3)|
|Jurisdiction|jurisdiction|golfcourse_evw|||
|TypeCategory||||cast(null as nvarchar(100)) as typecategory|
|FeatureStatus|featurestatus|golfcourse_evw|||
|sourcefc||||'GolfCourse' as sourcefc||
|GISOBJID|gisobjid|golfcourse_evw|||
|Shape|shape|golfcourse_evw|||

### schoolyard_to_playground_evw:
|Destination Column|Source Column|Source Table|Join|Method|
|------------------|-------------|------------|----|------|
|PropNum|gispropnum|schoolyard_to_playground_evw|||
|Prop ID|gispropnum|schoolyard_to_playground_evw|||
|Boro|department|schoolyard_to_playground_evw||dbo.fn_getpipboro(department)|
|AMPSDistrict|department|schoolyard_to_playground_evw||dbo.fn_getpipdistrict(department)|
|Prop Name|signname|schoolyard_to_playground_evw|||
|Site Name|signname|schoolyard_to_playground_evw|||
|Prop Location|location|schoolyard_to_playground_evw|||
|Site Location|location|schoolyard_to_playground_evw|||
|Acres|acres|schoolyard_to_playground_evw||round(acres, 3)|
|Jurisdiction|jurisdiction|schoolyard_to_playground_evw|||
|TypeCategory||||cast(null as nvarchar(100)) as typecategory|
|FeatureStatus|featurestatus|schoolyard_to_playground_evw|||
|sourcefc||||'Schoolyard To Playground' as sourcefc||
|GISOBJID||||null as gisobjid|
|Shape|shape|schoolyard_to_playground_evw|||

### structure_evw:
|Destination Column|Source Column|Source Table|Join|Method|
|------------------|-------------|------------|----|------|
|PropNum|gispropnum|structure_evw|||
|Prop ID|omppropid|structure_evw|||
|Boro|department|structure_evw||dbo.fn_getpipboro(department)|
|AMPSDistrict|department|structure_evw||dbo.fn_getpipdistrict(department)|
|Prop Name|description|structure_evw|||
|Site Name|description|structure_evw|||
|Prop Location|location|structure_evw|||
|Site Location|location|structure_evw|||
|Acres||||null as acres|
|Jurisdiction|jurisdiction|structure_evw|||
|TypeCategory||||cast(null as nvarchar(100)) as typecategory|
|FeatureStatus|featurestatus|structure_evw|||
|sourcefc||||'Structure' as sourcefc||
|GISOBJID|gisobjid|structure_evw|||
|Shape|shape|structure_evw|||

### unmapped_gisallsites_evw:
|Destination Column|Source Column|Source Table|Join|Method|
|------------------|-------------|------------|----|------|
|PropNum|gispropnum|unmapped_gisallsites_evw|||
|Prop ID|omppropid|unmapped_gisallsites_evw|||
|Boro|department|unmapped_gisallsites_evw||dbo.fn_getpipboro(department)|
|AMPSDistrict|department|unmapped_gisallsites_evw||dbo.fn_getpipdistrict(department)|
|Prop Name|signname|property_evw|unmapped_gisallsites_evw as l left join property_evw as r on l.gispropnum = r.gispropnum and l.omppropid != l.gispropnum|isnull([prop name], signname)|
|Site Name|name|unmapped_gisallsites_evw|||
|Prop Location|location|property_evw|unmapped_gisallsites_evw as l left join property_evw as r on l.gispropnum = r.gispropnum and l.omppropid != l.gispropnum|isnull([prop location], location)|
|Site Location|location|unmapped_gisallsites_evw|||
|Acres|acres|unmapped_gisallsites_evw||round(acres, 3)|
|Jurisdiction|jurisdiction|unmapped_gisallsites_evw|||
|TypeCategory||||cast(null as nvarchar(100)) as typecategory|
|FeatureStatus||||null as featurestatus|
|sourcefc||||'Unmapped' as sourcefc||
|GISOBJID||||null as gisobjid|
|Shape||||null as shape|

### restrictivedeclaratioinsite_evw:
|Destination Column|Source Column|Source Table|Join|Method|
|------------------|-------------|------------|----|------|
|PropNum|gispropnum|restrictivedeclarationsite_evw|||
|Prop ID|gispropnum|restrictivedeclarationsite_evw|||
|Boro|department|restrictivedeclarationsite_evw||dbo.fn_getpipboro(department)|
|AMPSDistrict|department|restrictivedeclarationsite_evw||dbo.fn_getpipdistrict(department)|
|Prop Name|signname|restrictivedeclarationsite_evw|||
|Site Name|signname|restrictivedeclarationsite_evw|||
|Prop Location|location|restrictivedeclarationsite_evw|||
|Site Location|location|restrictivedeclarationsite_evw|||
|Acres|acres|restrictivedeclarationsite_evw||round(acres, 3)|
|Jurisdiction|jurisdiction|restrictivedeclarationsite_evw|||
|TypeCategory||||cast(null as nvarchar(100)) as typecategory|
|FeatureStatus|featurestatus|restrictivedeclarationsite_evw|||
|sourcefc||||'RestrictiveDeclarationSite' as sourcefc||
|GISOBJID||||null as gisobjid|
|Shape|shape|restrictivedeclarationsite_evw|||