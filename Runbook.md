## Preparing for changes
1. ITT to backup and restore the accessnewpip database on the production OMP Server, including the jobs.

2. ITT to create the following linked servers on the production OMP Server. Linked servers should be created using alias to prevent changes to code in the event that the server DNS names change.
- Create a linked server to the production GIS server with the alias GISDATA.
- Create a linked server to the production data warehouse server with the alias DATAPARKS.

## Deploying the changes
3. 