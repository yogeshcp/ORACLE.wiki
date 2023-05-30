This work plan details the steps required to add a new cluster member to an active-active cluster on 11.2.0.4.  This process is executed in uptime and the new instance can be brought online any time after the GRID and RDBMS homes are created.  The work plan should be modified for the client environment and reviewed in Oracle CAB prior to execution.


Add a new database host to an existing Infiniband Cluster


Summary: 
This work plan details the steps required to add a new cluster member to an active-active cluster on 11.2.0.4.  This process is executed in uptime and the new instance can be brought online any time after the GRID and RDBMS homes are created.

Fill in the table below and replace tokens in the “<>” brackets throughout the document:

Description	token
Database name (lowercase)	<db name>
existing db host #1	<existing db host #1>
existing db host #2	<existing db host #2>
existing db host #3	<existing db host #3>
existing db host #4	<existing db host #4>
existing db host #5	<existing db host #5>
existing db host #6	<existing db host #6>
existing db host #7	<existing db host #7>
new additional host #1	<new additional host #1>
new additional host #2	<new additional host #2>
new additional instance (e.g. p9995)	<new additional instance>
second additional instance (e.g. p9996)	< second additional instance>


Review the DB Maintenance Checklist for additional steps not included in this work plan.

NOTE: Repeat all the following steps on ALL NEW hosts, if more than one are being added.

Prep Steps:
1.	Receive new hosts from Infrastructure team and use the wiki document to perform most of the remaining build steps.   
2.	Log a Ark provisioning request by selecting  “Add Database Nodes To Existing Cluster Preparation”  using this link
  https://automation.cernerasp.com/ark/  Only select the new host
3.	Run ib_setup.sh from wiki  to create bond1 and setup Infiniband. (Will need to get the previous pkey used)
4.	Create a “Co-pilot” sub-task in the JIRA and assign a DBA to review the build work.

5.	Setup passwordless ssh between all nodes for root and oracle, using /usr/local/cwx/ssh_setup.ksh.  Verify by running a remote command as in the following example.  Run this test as the root and oracle users.
e.g. 
for i in {1..7}; do ssh ihcutdb2$i date; done



6.	Verify that the new host is in the same datacenter as existing hosts by comparing /tmp/check_net.txt.  Also verify that the network card speeds are consistent among new and old hosts.
e.g 
	# cat /tmp/check_net.txt
bond0 bond0  170.71.237.229 10000Mb/s:Full:yes        D: 'KC1P35-RED(FOC2047R1HW)'    

7.	Determine if 724 Golden Gate is present and log JIRA to "CWxTI Availability" and state in the Jira the date and time.  They will need to add new thread(s) to the configuration.

8.	Request a new Kart audit for new hosts, and request to have them added to the current domain.  
•	Open http://knowledge.northamerica.cerner.net 
•	Select “Contact Us”
•	Select “Other”
•	Type in details asking for manual audits of new hostname(s).  This will create a JIRA.
•	Repeat the same steps, but this time state that the node(s) should be added to the domain (the total DB node list for your target domain), this is for continuous auditing of the new node(s). This will create another JIRA.

9.	Log CR for cross-presentation of all shared LUNs.
Log a “Storage Present/Unpresent” request in ask.cerner.com for all LUNs in all diskgroups that are shared in the cluster.  This includes GRID_DG, <db name>_DG1, and <db name>_DG_ARC.  It may also include diskgroups for admin, PowerInsight, and other databases.  These will be required on the new host(s) to install Oracle software.  NOTE – due to the risks of storage being cross-presented on hosts that are not using it, wait until a couple of days before you plan to add the new hosts to request this.  Once storage has been cross-presented, it will remain on the new hosts.
•	Run disk_usage_report.sh on the current nodes and select all Shared LUNs (GRID_DG, DG1, DG_ARC/FLASH) that need to be cross-presented and attach to the request.
•	Once this is completed, run ioscan to allow these LUNs to appear in disk_usage_report.sh.
•	Validate that the LUNs match existing hosts by capturing output from disk_usage_report.sh on all new hosts and one of the existing hosts.  Save these to the same directory on one host and run diff.
# disk_usage_report.sh |awk '{$4="";$6=""; print}' > /tmp/dur_`hostname`.out
# scp -p /tmp/dur_`hostname`.out <other host>:/tmp/
# diff <file 1> <file 2>
Correct any issues if LUNs are missing.
•	Once all LUNs have been verified, scan them in to ASM.
[root on <new additional host #1>]
# oracleasm scandisks
# oracleasm listdisks
•	Notify the Operations DBAs that no additional LUNs should be presented to the hosts without including the new hosts.

10.	Install and configure Patrol at http://taspmods151.cernerasp.com/patrol/.  Do not select the ORACLE KM from the Knowledge Modules list due to the pending OEM migration.

11.	Run the following commands to modify the directories created in build wiki the for the Oracle installation.
[root on <new additional host #1>]
rmdir /u01/grid/oracle/product/11.2.0.4/grid/lost+found
rmdir /u01/grid/oracle/product/11.2.0.4/grid/lost+found
chown oracle:oinstall /u01/grid/oracle/product/11.2.0.4/grid
chown oracle:oinstall /u01/oracle/product
mkdir /u02/diag
mkdir -p /u02/diag/rdbms/<db name>/<new additional instance>/trace
chown oracle:oinstall /u02/diag
chown oracle:oinstall /u01/oracle/product/11.2.0.4/db
rmdir /u01/oracle/product/11.2.0.4/db/lost+found
chown oracle:oinstall /u01/oracle/product/oraInventory
	
12.	Push grid software to <new additional host #1> from <existing db host #1>
[oracle on <existing db host #1>]
su - oracle 
export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
cd $GRID_HOME/oui/bin
export IGNORE_PREADDNODE_CHECKS=Y
./addNode.sh "CLUSTER_NEW_NODES={<new additional host #1>}" \ "CLUSTER_NEW_VIRTUAL_HOSTNAMES={<new additional host #1>-oracle}"
exit
•	If errors occur, correct those and retry the script.  Do not proceed otherwise.

13.	At the completion of addNode.sh, you will be instructed to run one or more scripts on the new cluster node.  Run those as instructed.
[root on <new additional host #1>]

14.	Verify that the new host appears in the cluster.
[root on <new additional host #1>]
export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
$GRID_HOME/bin/crsctl stat res -t

15.	Push RDBMS software to <new additional host #1> from <existing db host #1> 
[oracle on <existing db host #1>]
su - oracle
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
cd $ORACLE_HOME/oui/bin
export IGNORE_PREADDNODE_CHECKS=Y
./addNode.sh "CLUSTER_NEW_NODES={<new additional host #1>}"
exit oracle
exit
•	If files failed to copy due to permissions, modify those files to “4755” and try again, then change them back at the completion of the event.  In some cases, files were previously set to “4710”.
•	If errors occur, correct those and retry the script.  Do not proceed otherwise.

16.	At the completion of addNode.sh, you will be instructed to run one or more scripts on the new cluster node.  Run those as instructed.
[root on <new additional host #1>]




17.	Validate that the database home software has been populated.
[root on <new additional host #1>]
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db/
$ORACLE_HOME/bin/sqlplus

18.	Apply PI 4398 on the NEW host [root on <new additional host #1>] using this wiki.
19.	Run the date/time zone check between the existing and NEW host using the “Time Zone Script” in the build wiki. 
•	NOTE: Do this AFTER the Oracle software is pushed on the NEW host.
•	Verify that all nodes (NEW AND Existing) have the same time zone and correct any issues before continuing
20.	Login to ASM and create a pfile from the spfile.  Review the output and add instance-specific entries as needed.  audit_file_dest will need to be set for each new ASM instance.
[oracle on <existing db host #1>]
asm
sqlplus / as sysasm
SQL> create pfile='/home/oracle/pfiles/pfile_asm_mmddyyyy.ora' from spfile;
SQL> exit
# Review the file and log back in to SQL.  Apply any additional changes to the spfile with ‘alter system’ commands. (attach the asm pfile here for CAB review)
sqlplus / as sysasm
SQL> alter system set (parameter) scope=both/spfile sid=’*’;
SQL> exit
•	Attach an updated ASM pfile for CAB review

21.	Modify /home/oracle/.profile to add aliases and update with new grid & db home 
[oracle on <new additional host #1>]

22.	Verify that the oracle VIP is up on the new host.
[oracle on <new additional host #1>]
srvctl status vip -n <new additional host #1>

23.	Add the bond0 IP address (public host IP) under entry “REGISTRATION_INVITED_NODES_LISTENER_SCAN1” in listener.ora for each existing and new node.  Reload the listener on each host.
[oracle on all database hosts]
e.g.
# vi /u01/grid/oracle/product/11.2.0.4/grid/network/admin/listener.ora
…
REGISTRATION_INVITED_NODES_LISTENER_SCAN1=(170.71.237.208,170.71.237.210,170.71.237.212,170.71.237.214,170.71.237.230, 170.71.237.231,170.71.237.225)
	# lsnrctl reload listener 

24.	Verify that new hosts appear in TFA configuration and add if not.  See the wiki below for manual addition steps.
[oracle on <new additional host #1>
export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
$GRID_HOME/bin/tfactl status print
•	Wiki



25.	Add entries in tnsnames.ora files for the new instance(s).
[oracle on <existing db host #1>]
e.g. 
p3516.world =
 (DESCRIPTION =
   (ENABLE=BROKEN)
   (ADDRESS=(PROTOCOL=TCP)
     (HOST=ihcut-p351-scan)(PORT=1521))
   (CONNECT_DATA=
     (SERVER=DEDICATED)
     (SERVICE_NAME=p351.world)
     (INSTANCE_NAME=p3516))
 )

•	Run tns_check against the file to validate.
wget -O /tmp/tns_check.ksh https://raw.github.cerner.com/CWXTI/ggmig/master/tns_check.ksh
dos2unix /tmp/tns_check.ksh
chmod 755 /tmp/tns_check.ksh
chown oracle:oinstall /tmp/tns_check.ksh
 cd $ORACLE_HOME/network/admin
/tmp/tns_check.ksh tnsnames.ora
•	Copy new tnsnames.ora file to each cluster node.  If needed, add the instance stanza to application node tnsnames.ora files.

26.	In <new additional host #1> $ORACLE_HOME/dbs directory, copy password and init files from <existing db host #1> and rename for instance <new additional instance>
[oracle on <new additional host #1>]
cd /u01/oracle/product/11.2.0.4/db/dbs
scp <existing db host #1>:/u01/oracle/product/11.2.0.4/db/dbs/init<SID1>.ora init<newSID>.ora
scp <existing db host #1>:/u01/oracle/product/11.2.0.4/db/dbs/orapw<SID1> orapw<newSID>

27.	Set hugepages to match existing cluster nodes.
[root on <new additional host #1>]
	# hugepages --hugepages ######

28.	Check the existing nodes /usr/local/etc/maxcores file and match the NEW host.
[root on <new additional host #1>]
cat /usr/local/etc/maxcores
# If you need to modify the values
vi /usr/local/etc/maxcores

29.	Reboot node <new additional host #1> to ensure grid will be start automatically on NEW host.
[root on <new additional host #1>]
export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
$GRID_HOME/bin/crsctl stop crs
shutdown -r now


30.	Verify node and grid come up without issue. Ensure hugepages are allocated correctly.
[root on <new additional host #1>]
# hugepages --info

31.	Install DBA/RMAN toolkits. Copy over the CWX and RMAN files from the current secondary to NEW host. Use this link below to install these.
•	Wiki

32.	For clients using RIP RMAN backups, log a “Backup Request” asking that the new hosts be added to the RIP policy.

33.	Review parameter standards page with Operations DBA.

34.	Determine the number of undo datafiles in use for current instances and create a new undo tablespace, using the instance number for the tablespace number.
[oracle on <existing db host #1>]
sqlplus / as sysdba
SQL> select FILE_ID, FILE_NAME, TABLESPACE_NAME, (BYTES/1024/1024), (MAXBYTES/1024/1024) as MAXSIZE, autoextensible from dba_data_files where tablespace_name=upper('&1');

SQL> create undo tablespace UNDOTBS<#> datafile '+<DB NAME>_DG1' size 1024M autoextend on next 100m maxsize 32767m;
•	Run following statement multiple times to match the number of 32GB undo datafiles in other undo tablespaces: 
alter tablespace UNDOTBS<#> add datafile '+<DB NAME>_DG1' size 2067m autoextend on next 100m maxsize 32767M;

35.	Re-Review the host build wiki and complete all remaining steps that apply.

36.	Complete co-pilot review of host build for each new server several days before the event, log a proactive SR to the Oracle eSSC with details of the event and the work plan attached.  This will allow for quick assistance if any issues arise during the database upgrade.

37.	Run the Database maintenance reboot script 12 hours or more before the event.

Before Event - 30 mins before [<new additional host #1>]

1.	Run the Chef Database Maintenance script.
•	Check for long-running transactions and stop those before the event.
2.	Update spfile with parameters needed for the new instance.  The list below is not comprehensive and should be reviewed before the event using the standards wiki:
[oracle on <existing db host #1>]
e.g.
all SIDs:
alter system set log_archive_max_processes=<new value> scope=spfile sid=’*’;
<new additional instance>:
alter system set audit_file_dest='/u02/diag/rdbms/<db name>/<new additional instance>/trace' scope=spfile sid='<new additional instance>';
alter system set cluster_interconnects='<new IP Address>' scope=spfile sid='<new additional instance>';
alter system set instance_number=<instance number> scope=spfile sid='<new additional instance>';
alter system set thread=<#> scope=spfile sid='<new additional instance>';
alter system set undo_tablespace='UNDOTBS<#>' scope=spfile sid='<new additional instance>';
alter system set utl_file_dir='/u02/diag/rdbms/<db name>/<new additional instance>/trace' scope=spfile sid='<new additional instance>';

3.	Create 724 monitoring suppression.
[oracle on <existing db host #1>]
curl -Lk https://taspmoti01.cernerasp.com/zabbix/724_zabbix_maintenance.pl | perl - -s $HOSTNAME -d 7200

4.	Run the Chef Database Maintenance script. [ALL existing hosts]
•	It will create OEM blackouts, Zabbix suppressions, and other steps as directed.

Event: add new instance <new additional instance> on <new additional host #1>

1.	Before starting, IF 724 GG is in use, MAKE SURE you have someone from their team on and ready. They will need to modify the GG config with the NEW instance before you can start it.
!!!STOP HERE IF YOU NO ONE IS ON FROM THEIR TEAM!!!

2.	Determine size of existing redo log groups.
[oracle on <existing db host #1>]
SQL> select group#,thread#,bytes/1024/1024,members,status from v$log; 

3.	Add new redo log groups using the size above and enable.
[oracle on <existing db host #1>]
alter database add logfile thread <#>
group ## ('+<DB NAME>_DG1','+<DB NAME>_DG_ARC') size <#>G,
group ## ('+<DB NAME>_DG1','+<DB NAME>_DG_ARC') size <#>G,
group ## ('+<DB NAME>_DG1','+<DB NAME>_DG_ARC') size <#>G,
group ## ('+<DB NAME>_DG1','+<DB NAME>_DG_ARC') size <#>G;
alter database enable thread <#>;

4.	If a standby with real-time apply is in use, add standby redo logs on that host.  Use the query in step #1 to determine size.
[oracle on <standby host>]
# alter database stop managed recovery....
alter database add standby logfile thread <#>
group ## ('+<STBY_DB>_DG1','+<STBY_DB>_DG_FLASH') size <#>G,
group ## ('+<STBY_DB>_DG1','+<STBY_DB>_DG_FLASH') size <#>G,
group ## ('+<STBY_DB>_DG1','+<STBY_DB>_DG_FLASH') size <#>G,
group ## ('+<STBY_DB>_DG1','+<STBY_DB>_DG_FLASH') size <#>G,
group ## ('+<STBY_DB>_DG1','+<STBY_DB>_DG_FLASH') size <#>G;

5.	Startup instance <new additional instance> on <new additional host #1>
[oracle on <new additional host #1>]
$ORACLE_HOME/bin/srvctl add instance -d <db name> -i <new additional instance> -n <new additional host #1>
$ORACLE_HOME/bin/srvctl start instance -d <db name> -i <new additional instance>

6.	Verify the instance is in hugepages.
[oracle on <new additional host #1>]
# sudo /usr/local/bin/hugepages.sh –info

7.	Modify services to run on all nodes in the cluster, including the two new ones. 
[oracle on <existing db host #1>]
cd /atg/rac/
# Backup the current <db name> directory
cp -pr <db name> <db name>_ORIG
vi dm2_dbs_map_aaaa_<client>.dat (add <new additional instance> to ALL_INST variable at the top of file)
# generate new services scripts
./dm2_dbs_gen_db.ksh dm2_dbs_map_aaaa_<client>3.dat 

8.	Create a new script to modify services to include the new instances.
[oracle on <existing db host #1>]
cd /atg/rac/<db name>
cp srvctl_create_service_yyyy-mm-dd-hhmm.ksh srvctl_modify_services.ksh

# Modify the new file with the following commands:
sed -i 's/-l PRIMARY -y MANUAL -j LONG//g' srvctl_modify_services.ksh
sed -i 's/-l PRIMARY -y AUTOMATIC -j LONG//g' srvctl_modify_services.ksh
sed -i 's/add/modify/g' srvctl_modify_services.ksh
# sed -i 's/-r/-n -i/g' srvctl_modify_services.ksh
•	Verify that each line in the file appears similar to this example with no added fields:
$ORACLE_HOME/bin/srvctl modify service -s cust_p0584 -d p0584 -n -i p05841,p05842,p05843
•	Once the file is complete, execute it:
chmod 755 srvctl_modify_services.ksh
./srvctl_modify_services.ksh

9.	Copy the updated .dat file to the primary app node for future use.
[oracle on <existing db host #1>]
cd /atg/rac
scp -p dm2_dbs_map_aaaa_<client>.dat <primary app node>:/atg/rac/

10.	Start services on new instances from.
[oracle on <existing db host #1>]
cd /atg/rac/<db name>
./srvctl_start_service_yyyy-mm-dd-hhmm.ksh
# Note – ignore errors that services are already running on existing nodes.

11.	Verify services are running on all instances.
[oracle on <existing db host #1>]
$GRID_HOME/bin/crsctl stat res -w "STATE = OFFLINE" -t
srvctl status service -d <db name>




12.	Verify that the scan listener shows services running on the new instance registered.
[oracle on node running listener_scan1]
# Identify node running scan listener
srvctl status scan_listener
# Then run the following on that node
export TNS_ADMIN=$GRID_HOME/network/admin
lsnrctl status LISTENER_SCAN1 
•	e.g. output should show all instances for each services:
Service "scp80_p0584.world" has 3 instance(s).
  Instance "p05841", status READY, has 1 handler(s) for this service...
  Instance "p05842", status READY, has 1 handler(s) for this service...
  Instance "p05843", status READY, has 1 handler(s) for this service...
•	If the new instance does not appear in the output, the scan listener can be reloaded.  This is done in uptime but might briefly prevent a new session from connecting while services register again.
export TNS_ADMIN=$GRID_HOME/network/admin
lsnrctl reload LISTENER_SCAN1 

13.	Run sqlplus from app node, until it connects to new instances from that node.
[application node (oracle user)]
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/client
$ORACLE_HOME/bin/sqlplus v500@cclint_<db name>
(input password)
SQL> select instance_name from v$instance;
# Repeat this step until you successfully login to the new instance.

14.	Query all new instances for connections being made.
[oracle on <new additional host #1>]
SQL> select b.instance_name, count(*)
from gv$instance b, gv$session a
where a.inst_id = b.inst_id
group by b.instance_name
order by b.instance_name;

15.	Add the new instance to /etc/oratab.
[oracle on <new additional host #1>]

16.	Install OEM agents and verify that instances appear in OEM.  (note – it may take a while)

17.	Update tnsnames.ora file on dr nodes with new instance <new additional instance>.

18.	Run PI 2466.1 and check for any other uptime PIs using the PI fix script.


20.	Monitor connections on the instance to see if they are migrating from other existing instances and if sessions are connecting to their expected service.  The attached file contains some useful queries.
 

Risks:
New instances cause issues, including evictions, with current clustered instances.  PI 4398 should prevent instance evictions.

Backout Plan:
Shut down new instances and GRID on the new host(s).  The cluster will be in its previous configuration as far as inter-instance connections are concerned.
If necessary, perform steps in Database+De-Cluster+Steps to remove the node and instance from the cluster.


