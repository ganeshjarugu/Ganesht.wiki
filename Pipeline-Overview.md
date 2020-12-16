**CBO server build pipeline**
- This pipeline is used to build the CBO server using the infra, template and chef cookbooks and install the required applications.

**Migration pipeline**
- This pipeline is used to migrate the operating system of Windows 2003/W2008 to W2012 with the backup and restoring the data.
- IP address will change to xx.xx.1.1 for CBO servers.
- IP address will change to xx.xx.1.5/1.6 for ISS01/ISS03 server.
- Adding the MIGRATED tag to migrated servers.

**New store build pipeline**
- This pipeline is used to build the CBO server using the infra, template and chef cookbooks and install the required applications.
- Add the IP address of xx.xx.1.1 for newly built CBO server.

**DR pipeline**
- This pipeline is used to recover the failover of CBO server by building and restoring of CBO server backup from ISS02 server.
- IP address will change to xx.xx.1.1 for CBO servers.

**Rollback Pipeline**
- This pipeline is used to revert back the changes that are performed during the migration process.
- Enable the required services in ISS01 server.
- Change the IP address to xx.xx.1.1 if IP has changed during migration.