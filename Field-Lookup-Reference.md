These are the GIS feature classes (or tables with geographic information) and the corresponding columns that feed the vw_pip_sync view.
### property_evw:

|View Column|Source Column|Source Table|Method|
|-----------|-------------|------------|------|
|PropNum|gispropnum|property_evw||
|Prop ID|gispropnum|property_evw||
|Boro|department|property_evw|dbo.fn_getpipboro(department)|
|AMPSDistrict|department|property_evw|dbo.fn_getpipboro(department)|
|Prop Name|signname|property_evw||
|Site Name|signname|property_evw||
|Prop Location|location|property_evw||
|Site Location|location|property_evw||
|Acres|acres|property_evw|round(acres, 3)|
|Jurisdiction|jurisdiction|property_evw||
|TypeCategory|typecategory|property_evw||
|FeatureStatus|featurestatus|property_evw||
|sourcefc|N/A|N/A|'Property' as sourcefc|
|GISOBJID|gisobjid|property_evw||
|Shape|shape|property_evw||
