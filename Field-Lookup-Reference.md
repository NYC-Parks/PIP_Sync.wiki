These are the GIS feature classes (or tables with geographic information) and the corresponding columns that feed the vw_pip_sync view.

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
|Prop Name|signname|property_evw|playground_evw as l left join property_evw as r on l.parentid = r.propnum|isnull([prop name], signname)|
|Site Name|signname|playground_evw|||
|Prop Location|location|property_evw|playground_evw as l left join property_evw as r on l.parentid = r.propnum|isnull([prop location], location)|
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
|Prop Name|signname|property_evw|zone_evw as l left join property_evw as r on l.parentid = r.propnum|isnull([prop name], signname)|
|Site Name|signname|zone_evw|||
|Prop Location|location|property_evw|zone_evw as l left join property_evw as r on l.parentid = r.propnum|isnull([prop location], location)|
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
|Prop Name|signname|property_evw|golfcourse_evw as l left join property_evw as r on l.gispropnum = r.propnum|isnull([prop name], signname)|
|Site Name|name|golfcourse_evw|||
|Prop Location|location|property_evw|golfcourse_evw as l left join property_evw as r on l.gispropnum = r.propnum|isnull([prop location], location)|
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
|TypeCategory|typecategory|schoolyard_to_playground_evw|||
|FeatureStatus|featurestatus|schoolyard_to_playground_evw|||
|sourcefc||||'Schoolyard To Playground' as sourcefc||
|GISOBJID||||null as gisobjid|
|Shape|shape|schoolyard_to_playground_evw|||