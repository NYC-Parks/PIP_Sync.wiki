## Tables/views similar to Allsites
The below table lists all views and tables that are similar to the Allsites view that is generated in within OMP's database. If needed, these tables should be repointed to utilize the datawarehouse copy of OMP's Allsites.

|Table Name|Database|Object Type|Description|
|----------|--------|-----------|-----------|
|tbl_parksgis_allsites|systemdb|table||
|tbl_dm_allsites|systemdb|table||
|tbl_pps_allsites|systemdb|table||
|tbl_amps_ins_allsites_rated_prop_list|systemdb|table||
|tbl_parksgis_allsites|dwh|table||
|tbl_pip_allsites|dwh|table|A daily copy of the allsites view from accessnewpip, that is published to open data.|
|tbl_nonactive_parksgis_allsites|dwh|table||
|vw_gisallsites|parksgis|view||
|vw_web_inspected_sites|parksgis|view||
|vw_sites|parksgis|view||
|vw_pip_compatible_inspected_sites|parksgis|view||
|tbl_allsites_pip_static|parksgis|table||
|tbl_allsites_pip_static2|parksgis|table||

## Source Tables/Views (for vw_pip_sync) require column removal
|Table Name|Database|Object Type|Columns to Remove|
|----------|--------|-----------|-----------|
|property_evw|parksgis|view||
|property|parksgis|table||
|playground_evw|parksgis|view||
|playground|parksgis|table||
|greenstreet_evw|parksgis|view||
|greenstreet|parksgis|table||
|zone_evw|parksgis|view||
|zone|parksgis|table||
|golfcourse_evw|parksgis|view||
|golfcourse|parksgis|table||
|schoolyard_to_playground_evw|parksgis|view||
|schoolyard_to_playground|parksgis|table||
|structure_evw|parksgis|view||
|structure|parksgis|table||
|unmapped_gisallsites_evw|parksgis|view||
|unmapped_gisallsites|parksgis|table||
|restrictivedeclarationsite_evw|parksgis|view||
|restrictivedeclarationsite|parksgis|table||

|Column Name|property_evw|playground_evw|greenstreet_evw|zone_evw|golfcourse_evw|schoolyard_to_playground_evw|structure_evw|unmapped_gisallsites_evw|restrictivedeclarationsite_evw|
|-----------|------------|--------------|---------------|--------|--------------|----------------------------|-------------|------------------------|----------------------|
GISDistrict
PermitDistrict
GISBoro
GIS Site Location
CSCount
PIP_PROP_ID
pipCreated
GISCreated
Category
Sub-Category
Comments
Rated
Reason Not Rated
Sub-Properties Rated
Sub-Property
GSGroupProject
LastInspection
LastInspectDate
LastInspectedSeason
LastInspectedRound
LastInspectYear
Sort
Safety Index
Map # (Hagstrom)
Map Grid (Hagstrom)
Council District
ZipCode
PIPZipCode
COMMUNITYBOARD
TypeCategory
ComfortStation