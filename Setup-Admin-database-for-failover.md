Note

This WI is to set up an admin database for failover.

    In the below example, indianadb1 is the primary node and indianadb2 is a secondary node for the admin database
    In the active-active configuration where there are more than two nodes in the cluster, the last two nodes will be used to set up admin database for failover.

1. Determine if failover is configured for the admin database
`export GRID_HOME= <GRID HOME PATH>`
`export DB_HOME=<DB HOME PATH>`
`export ORACLE_HOME=$DB_HOME  `
  
$GRID_HOME/bin/crsctl status resource ora.admin.db -p | grep -E ‘HOSTING_MEMBERS|INSTANCE_FAILOVER’

2. Gather the current GRID configuration
export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
export DB_HOME=/u01/oracle/product/11.2.0.4/db
export ORACLE_HOME=$DB_HOME  
  
$GRID_HOME/bin/crsctl stat res -t 

3. If the database exists and is registered with the OCR, skip to next step
$ORACLE_HOME/bin/srvctl add database -d admin -o /u01/oracle/product/11.2.0.4/db -p +P1234_DG1/admin/spfileadmin.ora -n admin -r primary -s open -y automatic -m world -a "P1234_DG1, P1234_DG_ARC"
$ORACLE_HOME/bin/srvctl add instance -d admin -i admin1 -n indianadb2
$ORACLE_HOME/bin/srvctl start database -d admin  

4. Copy all of the administration directories for the database from the existing, primary node to the secondary node
scp -pr /u02/diag/rdbms/admin indianadb2:/u02/diag/rdbms/ 

5. Copy all $ORACLE_HOME/dbs contents from the primary node to the secondary node
scp -p $ORACLE_HOME/dbs/*admin* indianadb2:$ORACLE_HOME/dbs/ 

6. Update the GRID configuration
$GRID_HOME/bin/crsctl modify resource ora.admin.db -attr "HOSTING_MEMBERS='indianadb1 indianadb2' PLACEMENT='favored'"
$GRID_HOME/bin/crsctl modify resource ora.admin.db -attr "USR_ORA_INST_NAME=admin1"
$GRID_HOME/bin/crsctl modify resource ora.admin.db -attr "USR_ORA_INST_NAME@SERVERNAME(indianadb1)='admin1'"
$GRID_HOME/bin/crsctl modify resource ora.admin.db -attr "USR_ORA_INST_NAME@SERVERNAME(indianadb2)='admin1'"
$GRID_HOME/bin/crsctl modify resource ora.admin.db -attr "INSTANCE_FAILOVER=1"
$GRID_HOME/bin/crsctl status resource ora.admin.db -p | grep -E ‘HOSTING_MEMBERS|INSTANCE_FAILOVER’
 
 
Note: For 19c GRID/ASM, In order to modify the resource with crsctl, you have to use -unsupported' at the end.
For example:
$GRID_HOME/bin/crsctl modify resource ora.admin.db -attr "HOSTING_MEMBERS='indianadb1 indianadb2' PLACEMENT='favored'" -unsupported

7. Cycle the database and change it to archive log mode if it's in NOARCHIVELOG mode.
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
 
$ORACLE_HOME/bin/srvctl stop database -d admin
 
sql> startup mount exclusive
 
8. Turn on ArchiveLog Mode
sql> alter database archivelog;
SQL> shutdown immediate;
 
$ORACLE_HOME/bin/srvctl start database -d admin

9. Verify the cluster status
$GRID_HOME/bin/crsctl stat res -t
Note: The admin database instance can be seen running on its primary node
 
### Relocate the Instance to the secondary
$GRID_HOME/bin/crsctl relocate resource ora.admin.db -n indianadb1 -f
 
 
You may have to use -unsupported at the end of the command if GRID/ASM is 19c.
 
###Screentshot of successful failover will look like this
Attempting to stop `ora.admin.db` on member `indianadb2`
Stop of `ora.admin.db` on member `charncdb15` succeeded.
Attempting to start `ora.admin.db` on member `indianadb1`
Start of `ora.admin.db` on member `indianadb1` succeeded.
 
Verify ADMIN DB failover
$GRID_HOME/bin/crsctl stat res -t
 
Verify ADMIN DB is running on the right node
Primary Node
ps -ef|grep pmon
 
Secondary Node
ps -ef|grep pmon

Relocate back to primary instance
$GRID_HOME/bin/crsctl relocate resource ora.admin.db -n indianadb2 -f
 
You may have to use -unsupported at the end of the command if GRID/ASM is19c.

Verify hugepages
hugepages.sh --info