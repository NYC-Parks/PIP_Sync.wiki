These are the GIS feature classes (or tables with geographic information) and the corresponding columns that feed the vw_pip_sync view.
### property_evw

|View Column|Source Column|Source Table|Method|
|-----------|-------------|------------|------|
|PropNum|gispropnum|property_evw|raw|
|Prop ID|gispropnum|property_evw|raw|
|Boro|department|property_evw|dbo.fn_getpipboro(department)|
|AMPSDistrict|department|property_evw|dbo.fn_getpipboro(department)|
|Prop Name|signname|property_evw|raw|
|Site Name|signname|property_evw|raw|
|Prop Location|location|property_evw|raw|
|Site Location|location|property_evw|raw|
|Acres|acres|property_evw|round(acres, 3)|
|Jurisdiction|jurisdiction|property_evw|raw|
|TypeCategory|typecategory|property_evw|raw|
|FeatureStatus|featurestatus|property_evw|raw|
|sourcefc|N/A|N/A|Explicitly set as 'Property'|
|GISOBJID|gisobjid|property_evw|raw|
|Shape|shape|property_evw|raw|
