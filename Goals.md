The immediate goal of this project is to deliver a tool and process to OMP that is documented, transparent and empowers OMP to perform their duties more efficiently while managing significantly less data

While not in the scope of this immediate project, the following tasks are known.

1. DWH/SystemDB ETLs that reference the rated column from OMP will need to be edited to point to a new data source (not dissimilar to structures). The obvious starting point for these updates would be for any tables or views with "allsites" in their name. OMP **must be** consulted on this step to ensure that certain information is not widely distributed. 

2. Updating the source data in GIS and removing lots of columns from lots of layers. With the PIP information moving back to being managed within the PIP database, GIS tables will now hold redundant and out of date information that will need to be removed in order to avoid confusion or misuse of data.