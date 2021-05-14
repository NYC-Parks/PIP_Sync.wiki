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

|Column Name|property_evw|playground_evw|greenstreet_evw|zone_evw|golfcourse_evw|schoolyard_to_playground_evw|structure_evw|unmapped_gisallsites_evw|restrictivedeclarationsite_evw|
|-----------|------------|--------------|---------------|--------|--------------|----------------------------|-------------|------------------------|----------------------|
CSCount|X|X|
pipCreated|X|X|
GISCreated|||
Category|X|X|
SubCategory|X|X|
Comments||X|
comments_1|X|X|
PIP_Ratble|X|X|
Reason_Not_Rated|X|X|
Sub_Properties_Rated|X|X|
Sub_Property|X|X|
GSGroupProject|X|X|
LastInspection||
LastInspectDate||
LastInspectedSeason||
LastInspectedRound||
LastInspectYear||
Sort|X|X|
Safety_Index|X|X|
Map____Hagstrom_|X|X|
Map_Grid__Hagstrom_|X|X|
TypeCategory||X|
ComfortStation|X|X|
CouncilDistrict|X|X|
ZipCode|X|X|
PIPZipCode|X|X|
COMMUNITYBOARD|X|X|
PermitDistrict|X|X|
|GISPARKDISTRICT|X|X|