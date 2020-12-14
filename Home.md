o	# CBO server build pipeline
o	This pipeline is used to build the CBO server using the infra, template and chef cookbooks and install the required applications.
o	Migration pipeline
o	This pipeline is used to migrate the operating system of Windows 2003/W2008 to W2012 with the backup and restoring the data.
o	IP address will change to xx.xx.1.1 for CBO servers.
o	IP address will change to xx.xx.1.5/1.6 for ISS01/ISS03 server.
o	Adding the MIGRATED tag to migrated servers.
o	New store build pipeline
o	This pipeline is used to build the CBO server using the infra, template and chef cookbooks and install the required applications.
o	Add the IP address of xx.xx.1.1 for newly built CBO server.
o	DR pipeline
o	This pipeline is used to recover the failover of CBO server by building and restoring of CBO server backup from ISS02 server.
o	IP address will change to xx.xx.1.1 for CBO servers.

o	Rollback
o	This pipeline is used to revert the changes that are performed during the migration process.
o	Enable the required services in ISS01 server.
o	Change the IP address to xx.xx.1.1 if IP has changed during migration.
