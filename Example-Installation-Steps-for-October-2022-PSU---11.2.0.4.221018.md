
    Introduction
    Oracle JavaVM Component Database PSU
    Oracle 32-bit Software
    Installation Steps
    Determine which PSU is installed now
        Node Preparation
            Backup Oracle Software
            Create a Staging Area
            Download Software
                Download Patches
            Unzip Patches
            Find/Create ocm.rsp
            Verify /tmp partition
            Check Free Disk Space
        Install OPatch 11.2.0.3.37
            Grid Home
            Database Home
        Verify OPatch 11.2.0.3.37 is installed
            Grid, Database and client Homes
        Check for Conflicts
        Save Invalid Object List
        Rolling Downtime for a Cluster / Downtime for a Single Database Server
        Unset Link Paths
        ROLLBACK Conflicting Patches in the DB home
            For RDBMS homes with 11.2.0.4.220418
            For RDBMS homes with 11.2.0.4.220719
        Apply GI PSU to GRID and DB homes
            Patch GRID and DB Homes Together
                Apply additional patches to GRID HOME 
                Apply Patches 18633374 & 34903594
            Patch GRID and DB Homes Separately
                Apply patches to the GRID HOME: 
                Apply additional patches to GRID HOME 
                Apply Patches 18633374 & 34903594
                Apply patches to the DB HOME: 
        Log Files
        Apply additional RDBMS patches
            Starting with Database Patch Set Update 11.2.0.4.220419
            Starting with Database Patch Set Update 11.2.0.4.220719
        Verify Expected Patches are Installed
        Reset Backup Job Permissions
        Prepare to reboot (Linux Only)
            Shutdown all GRID/CRS resources
            Reboot DB node
        Oracle Application Startup
        Repeat for Remaining Nodes in a Cluster
    GI PSU Post Installation
        Execute Catbundle
        Verify registry$history
        Compare & Recompile Invalid Objects
        Upgrade Oracle Recovery Manager Catalog
        Restart Standby
    Risks
    Criteria for Success
    Backout Plan


Introduction

The following commands can be used as a template to install the following Oracle patches, including the Oracle Patch Set Update 11.2.0.4.221018 (October 2022), to 11.2.0.4 GRID, and RDBMS software installations (product, home, kernel,etc.).

Which patches will need to be installed will depend on which patches are currently installed (i.e. Database PSU 11.2.0.4.220719, Database PSU 11.2.0.4.220419, interim, overlay, etc.) and what 11.2.0.4 homes are in use on all application and database tier hosts in the domain.  All applicable patches, including patches applicable to the Oracle client software, should be installed within a 30 day period.

The information in this page assumes the following:

    The Database PSU 11.2.0.4.220719 or 11.2.0.4.220419, and all related patches recommended are installed in Grid and RDBMS homes.
    The Database PSU 11.2.0.4.201020, and all related patches recommended are installed in the Client homes if 11.2. the client is used. There is not a PSU release for client homes with the October 2022 Patch Set Update Release by Oracle.

If Database PSU 11.2.0.4.220419 is installed, then it is not necessary to Install Database PSU 11.2.0.4.220719 prior to installing Database PSU 11.2.0.4.221018.  Any patches that are not PSU must still be installed, but they will be included in the instructions for two PSU release cycles.  The wiki page Installing/Skipping more than one Patch Set Update (PSU) contains additional information recommended Patch Set Update (PSU) patching process.


34536853	

Oracle Grid Infrastructure Patch Set Update 11.2.0.4.221018 (October 2022) (Includes Database PSU 11.2.0.4.221018)

Patches installed as Part of this GI PSU Patch

34386237 - DB PSU 11.2.0.4.221018 (INCLUDES CPUOCT2022) (Both DB Homes and Grid Home)

32758914 - OCW PATCH SET UPDATE 11.2.0.4.210720 (Both DB Homes and Grid Home)

33112794- ACFS PATCH SET UPDATE 11.2.0.4.210720 (Only Grid Home)
	

PSU
	

GRID,RDBMS
	

ALL UNIX
18633374	COPYING ACROSS REMOTE SERVERS: ASMCMD-8016, ORA-17628, ORA-17630, ORA-06512	Overlay 11.2.0.4.220719	GRID	ALL UNIX
34903594	MERGE REQUEST ON TOP OF DATABASE PSU 11.2.0.4.210119 FOR BUGS 32958186 13407772 (replaces 32958186 or 33921506)	Overlay 11.2.0.4.210119	GRID, RDBMS	ALL UNIX
6880880	OPatch 11.2.0.3.37	Base	GRID,RDBMS	ALL UNIX



The following table contains an estimated elapsed times to execute the Oracle opatch installation command for each patch in a single home on a single server for each operating system. Actual times are likely to be different than these estimated times. The times are provided as a rough estimate only. The times do not include other related tasks like stopping or starting applications.

34536853
	

GRID PSU
	

AIX
	

GRID
	

39

34386237
	

GRID PSU
	

AIX
	

DB
	

12

34536853
	

GRID PSU
	

Linux
	

GRID
	

8

34386237
	

GRID PSU
	

Linux
	

DB
	

4

18633374

34903594
	Additional patches	AIX	GRID	3

18633374

34903594
	Additional patches	Linux	GRID	2

34903594
	Additional patches	AIX	DB	13

34903594
	Additional patches	Linux	DB	11

Note

This is an example workplan ONLY. It should be modified to match the local, unique configuration.


Oracle JavaVM Component Database PSU

Oracle recommends applying the latest OJVM PSU patch to ALL databases that have Oracle JavaVM present in the database, regardless of whether you are explicitly using it or not. Oracle states that "Even if Oracle JavaVM is not present in the database it is best practice to install the OJVM PSU in case a new database is created in the ORACLE_HOME." However, JavaVM should not be present in a database used for. The installation of the patch requires a cluster-wide database downtime. Due to these two conditions,  does not recommend these patches and this document will not contain details on the installation of patch 31720783 "Oracle JavaVM Component 11.2.0.4.201020 Database PSU (October 2020)". is not distributing this patch through the web site https://distributions.com. If the patch is necessary for a specific database, please contact The Solution Works team for assistance in acquiring the patch.

Run the following select in each database to check if it has Oracle JavaVM present:

SELECT version, status FROM dba_registry WHERE comp_id='JAVAVM';

If "STATUS" is "VALID" then it is recommended to install OJVM PSU for this database.

If no rows are returned OR "STATUS" is "REMOVED" then Oracle JavaVM is not present in the database. Although this database does not have JavaVM present it is still considered best practice by Oracle,to install OJVM PSU to protect any database subsequently created in the ORACLE_HOME.

References: Oracle Recommended Patches – "Oracle JavaVM Component Database PSU" (OJVM PSU) Patches (Doc ID 1929745.1)
Oracle 32-bit Software

Patches for Oracle 32-bit Database Client software may be requested, if needed. 

The change is only expected to be related to jdk updates for the Oracle 19 32-bit run-time client for AIX and Millennium 2015.01.     It is unlikely that other 32-bit patches will exist.

Contact a DBA from Works that manages the database or use https://eservice.com/ to create a request for Oracle_SWx to request a specific patch.
Installation Steps

The following steps outline how to apply these patches in a rolling fashion on a multi-node Oracle GRID Clusterware configuration. Each node must be patched individually. Do not patch multiple nodes at the same time.

Note

The installation of a patch, or a series of patches within the same workplan, must be completed on all nodes of a cluster before a different patch is applied with “opatch apply” or “opatch napply”. For example, it is not valid to install a patch on one node of a cluster with “opatch apply -local” and then to apply a different patch to all nodes of the cluster with “opatch apply”. This process will corrupt the inventory and prevent additional patching of the Oracle home on the node where the first patch should have been installed using “opatch apply -local”, but was not installed.

Note

The process uses both the root and oracle users. A single process may be used by switching between the users. Multiple processes may be used, where at least one process is using the root account and one process is using the oracle account. You must be aware of environment information like user, node, environment variables, current directory, etc.
Determine which PSU is installed now

There are differences in the process, depending on which PSU is currently installed. This can be checked with "opatch lsinventory".
Example of 11.2.0.4.181016

su - oracle
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
$ORACLE_HOME/OPatch/opatch lsinventory | grep description 

Patch description: "OCW Interim patch for 23186035"
Patch description: "Database Patch Set Update : 11.2.0.4.181016 (28204707)"
Patch description: "ORACLE JAVAVM COMPONENT 11.2.0.4.1 DATABASE PSU (OCT2014)"

Node Preparation
Backup Oracle Software

Note

Verify that the Oracle Homes that will be patched (i.e. GRID Home, DB Home, CLIENT Home, and the Central Inventory) are backed up. This may be needed if the PSU and additional patches need to be backed out.

The following commands only apply to environments hosted by Works.
Works Example

/usr/openv/netbackup/bin/bplist -C ${HOSTNAME%%.*}_bk.com -t 0 -R -l -b /u01/oracle/product/11.2.0.4/db 

/usr/openv/netbackup/bin/bplist -C ${HOSTNAME%%.*}_bk.com -t 0 -R -l -b /u01/grid/oracle/product/11.2.0.4/grid 

/usr/openv/netbackup/bin/bplist -C ${HOSTNAME%%.*}_bk.com -t 0 -R -l -b /u01/oracle/product/oraInventory 

Create a Staging Area

Note

Patches must be located on every server in the cluster, since patches are installed from each node of the cluster.

Sign in as the oracle user, and set the following environment variables.

su - oracle 
export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
export DB_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_HOME=$GRID_HOME 

Create a stage location and download the Oracle patches into it.

Note

If the stage directories cannot be created by the oracle user, create them as the root user, verify the directory permissions are 755 (drwxr-xr-x), change the owner to oracle and the group to oinstall, and switch back to the oracle user.

mkdir -p <stage> (i.e. /u01/patches/11204_221018)
mkdir <stage>/gi_psu       

Update the permissions and owner, if needed.

chmod -R 755 <stage> 
chown -R oracle:oinstall <stage> 

The disk space requirements for the staging area are in the following table.
AIX	9.0G

Linux
	

7.5G 
Download Software

Download the Patch Set Update for October 2022 and the new Oracle patches that are recommended this quarter. 
Download Patches

The patches can be electronically downloaded from Distributions. Access is granted based upon up-to-date Oracle Maintenance contracts through Corporation. From the Distributions home page follow the path Distributions | Downloads | Partners | Oracle.

    Distributions Home Page
    Help for Downloading Software 

associates will need to obtain the software from the ftp server taspmoftpt01.

The patches are all contained in a single zip file.

    PSU_11204_221018_Patches_for_AIX64-5L.zip
    PSU_11204_221018_Patches_for_Linux-x86-64.zip

Example zip file names

p6880880_112000_Linux-x86-64.zip 
p18633374_11204220719_Linux-x86-64.zip 
p34536853_112040_Linux-x86-64.zip
p34903594_11204221018_Linux-x86-64.zip

Unzip Patches

As the oracle user, unzip the patches into the appropriate directory structures. If the unzip of any patch asks the following, please select "y" for yes: replace PatchSearch.xml? [y]es, [n]o, [A]ll, [N]one, [r]ename: "unzip -o" will overwrite files WITHOUT prompting.

su - oracle 
cd <stage> 
$ORACLE_HOME/bin/unzip -q -o PSU_11204_221018_Patches_for_*.zip                            
$ORACLE_HOME/bin/unzip -q -o p34536853_112040*.zip -d ./gi_psu                  #Grid PSU. Contains DB PSU
$ORACLE_HOME/bin/unzip -q -o p18633374_11204*.zip                               #ALL UNIX
$ORACLE_HOME/bin/unzip -q -o p34903594_11204*.zip                               #ALL UNIX

Find/Create ocm.rsp

Note

The ocm response file must exist on every node that patches will be installed for, since "opatch auto" is executed on every node. There may be multiple ocm.rsp files (i.e. grid home, db home, /home/oracle, etc.). They should all be the same. Choose any of the available files.

Find the ocm.rsp file to use with "opatch auto". Use root to reduce permission errors.

su - root 
find / -name ocm.rsp 
exit 

Create ocm.rsp, if it does not exist, using the oracle account.

cd /home/oracle 
$ORACLE_HOME/OPatch/ocm/bin/emocmrsp 

ls -l /home/oracle/ocm.rsp 
-rw-r--r-- 1 oracle oinstall 623 Mar 05 13:21 /home/oracle/ocm.rsp 

Example output from emocmrsp

$ORACLE_HOME/OPatch/ocm/bin/emocmrsp 
OCM Installation Response Generator 10.3.4.0.0 - Production 
Copyright (c) 2005, 2010, Oracle and/or its affiliates. All rights reserved. 

Provide your email address to be informed of security issues, install and 
initiate Oracle Configuration Manager. Easier for you if you use your My 
Oracle Support Email address/User Name. 
Visit http://www.oracle.com/support/policies.html for details. 
Email address/User Name: 

You have not provided an email address for notification of security issues. 
Do you wish to remain uninformed of security issues ([Y]es, [N]o) [N]: Y 
The OCM configuration response file (ocm.rsp) was successfully created. 

Note

When prompted for "Email address/User Name:" you have the option to provide one, or leave it blank. standard is to not provide an "Email address/User Name:".


Verify /tmp partition

Oracle OPatch tool uses world-writable directory "/tmp" to execute binaries.

If "noexec" is set on /tmp partition, patching will fail. This will need to be removed temporarily.

The /tmp partition needs to be set to "exec" when patching Oracle software.
Linux Example

To verify that binaries can be directly executed from the /tmp directory, run the following command.

$ grep '\s/tmp' /etc/fstab

The resulting output will show whether the /tmp partition has the "noexec" flag set. If the /tmp partition does have the noexec flag set, remove noexec from /etc/oratab for /tmp temporarily and remount /tmp partition.

$ mount -o remount, exec /tmp


Check Free Disk Space

Verify the file system that contains the Oracle software(i.e. /u01, /u01/grid/oracle/product/11.2.0.4/grid, /u01/oracle/product/11.2.0.4/db, etc.) has at least 30 GB of free space. Oracle's patching process will check for and require more disk space than will actually be consumed at the end, but temporary space is required while the patches are being applied.
Linux Example

 df -h /u01 

Thirty gigabytes of storage space is the maximum amount that may be needed across all platforms used with assuming one GRID home and one RDBMS home will be patched on each server. The requirements for the current environment may be found by determining the space required for each patch and each Oracle home as given by the command "opatch prereq CheckSystemSpace". The "Space Needed" includes temporary space, which will not be used once the patch is completely installed. The space is still needed during the installation of the patch.

Examples for patch 33248354

$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseDir ./gi_psu/34536853 -oh $GRID_HOME

grep Space $GRID_HOME/cfgtoollogs/opatch/opatch<date>.log 

Linux: Space Needed : 1154.372MB
AIX: Space Needed : 12096.207MB


$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseDir ./gi_psu/34536853 -oh $DB_HOME

grep Space $DB_HOME/cfgtoollogs/opatch/opatch<date>.log 
Linux: Space Needed : 4543.946MB
AIX: Space Needed : 480.928MB

Install OPatch 11.2.0.3.37

The October 2022 PSU requires OPatch version 11.2.0.3.37 in order for the PSU to be installed successfully. You must install OPatch 11.2.0.3.37 before applying the PSU.

Opatch 11.2.0.3.37 can be installed in uptime. You do not need to shut down the grid or database or client homes to install OPatch 11.2.0.3.37

Grid Home

su - root

whoami #should be root

export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid

#Make a backup of current OPatch for Grid home
cd $GRID_HOME
mv OPatch OPatch_old1

#Install OPatch into the GRID Home
cd <stage>
unzip p6880880_112000_*.zip -d $GRID_HOME

cd $GRID_HOME
chown -R oracle:oinstall OPatch

Database Home

su - oracle

whoami #should be oracle

export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db

#Make a backup of current OPatch for DB Home
cd $ORACLE_HOME
mv OPatch OPatch_old1

#Install OPatch into the DB Home
cd <stage>
unzip p6880880_112000_*.zip -d $ORACLE_HOME



Verify OPatch 11.2.0.3.37 is installed

su - oracle

#Unset Link Paths
Grid, Database and client Homes

whoami #should be oracle

export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db

#Grid Home
$ORACLE_HOME/OPatch/opatch version -oh $GRID_HOME
#OPatch Version: 11.2.0.3.37

#Database Home
$ORACLE_HOME/OPatch/opatch version -oh $ORACLE_HOME
#OPatch Version: 11.2.0.3.37


Check for Conflicts

As the oracle user, run the following commands to check for patches that may conflict with the PSU.

Note

This should be done once for the cluster, not once for each server in the cluster.

cd <stage> 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
$ORACLE_HOME/OPatch/opatch prereq checkConflictAgainstOH -phBaseDir ./gi_psu/34536853
  

export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/OPatch/opatch prereq checkConflictAgainstOH -phBaseDir ./gi_psu/34536853


Its expected that few patches will need to be rolled back as conflicts do occur with patches that are installed. 

Ignore any conflicts for previous PSUs, since they are cumulative.


Save Invalid Object List

Any databases that have invalid objects after the execution of catbundle/postsql should have utlrp.sql run to revalidate those objects.

Save the list of all invalid objects before the PSU install takes place and spool the results to an output file.

Example

# As Oracle
 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
export ORACLE_SID=<database_sid>
 
$ORACLE_HOME/bin/sqlplus / as sysdba

@?/rdbms/admin/utlrp.sql
set serveroutput on
spool invalid_object_count_pre.log;
set lines 132
set pages 100
column owner format a30;
column object_name format a60;
select owner, object_name, object_type from dba_objects where status != 'VALID' ORDER BY 1,2,3;

exit

Rolling Downtime for a Cluster / Downtime for a Single Database Server

Works associates should verify with the Production Owner that IRC alarm suppression is on.

A related optional step is to create a scheduled blackout in OEM:

    Locate and select the host in OEM.
    From the Host menu, select Monitoring > Blackouts

    Stop application servers

    The application servers should not be stopped if only the GI PSU will be applied in a multi-node Oracle cluster with a RAC database.

    If the environment has just one database server and the GI PSU is being applied to the Oracle software on this node, then the application servers for the environment must be stopped.

    As the environment user (d_<env>), shut down all application servers on all application hosts/nodes using the appropriate environment-specific shutdown procedures.

    su - d_<env> 
    scp 
    scp> stop -all 


    If the October 2022 PSU will be applied to the Oracle 11.2 64-bit or 32-bit client software on the application hosts, the environment must be stopped on the node where this will be done. The Database PSU patch can be installed in the client's home on one node at a time. A planned failover of is not recommended, since the elapsed time for this installation is 5 minutes or less. A planned failover is an option if desired. When the environment is stopped on a single application host/node, be aware that any services that are restricted to a single host (i.e. interfaces) will be unavailable while the patch is being installed on that server (host, node). There may be a delay in processing some MQ records. There may be issues with security servers that are not running from WAS, but none are expected. Stopping and starting the environment on a single node is believed to have the least impact.

    As the environment user (d_<env>), shutdown the environment on the one application host/node where the client software will be patched.

    su - root 
    newgrp - d_<env> 
    esm stop 
    scp 
    scp > stop -all 
    # 2015.01 and forward:
    $cer_proc/terminate_domain.ksh $environment 0 Y N 

    # pre-2015.01:
    $cer_proc/terminate_cmb.ksh $environment 0 Y N
    echo Y | $cer_proc/delete_cmb_gs.ksh $environment
    mbt -ctrl

    https://wiki.com/display/public/reference/Stop+and+Start+a+omain.

    Application failover is recommended for domains that have more than one application host.  The Clusterware resource (service, resource group, package) should be relocated to another application host before applying the Oracle Client software patches on the application host and then relocated back to the current application host after the Oracle Client software patches have been applied. 

    Commands that stop the domain, not relocate single instance application servers, may be used but will prevent the use of any single instance application servers that are active on the current application host. 



    Stop OEM Agent

    su - oracle 
    statusAgent 
    stopAgent 



    Shutdown Golden Gate (if running):

    Disable Auto Start for Golden Gate, if it is configured.

    vi /atg/dr/DR_ENV_<Environment name>
    AUTO_START_MGR="FALSE"

    /atg/dr/<environment name>/v5.2/bin/dr_menu.ksh
    Enter 2 for MAINTENANCE OPTIONS:
    Enter 1 for PUSH ENVIRONMENT FILE TO ALL NODES:


    Stop Golden Gate on the Source DB node to stop all extract and pump processes.

    $cd /home/oracle/ggs 
    $export LD_LIBRARY_PATH=$ORACLE_HOME/lib 
    $./ggsci 
    $GGSCI> info all 
    $GGSCI> stop mgr 
    $GGSCI> stop * 
    $GGSCI> info all 


    Identify any target 724 Read Only nodes that are running golden gate and log into them to stop golden gate processes.

    Note

    These patches may be installed during the current event or later for any target 724 Read Only databases using golden gate.

    grep rmthost /home/oracle/ggs/dirprm/ROPUMP*.prm | awk '{print $2}' | tr -d “,” 

    ssh <724 Read Only node> 

    $cd /home/oracle/ggs 
    $export LD_LIBRARY_PATH=$ORACLE_HOME/lib 
    $./ggsci 
    $GGSCI> info all 
    $GGSCI> stop mgr 
    $GGSCI> stop * 
    $GGSCI> info all 


    Identify any target 724 Downtime Viewer nodes that are running golden gate and log into them to stop golden gate processes.


Note

These patches may be installed during the current event or later for any target 724 Downtime Viewer databases using golden gate. Patches should only be installed if oracle version is 11.2.0.4.

grep rmthost /home/oracle/ggs/dirprm/MTPUMP*.prm | awk '{print $2}' | tr -d “,” 

ssh <724 DTV Midtier Node> 

Determine the oracle version.

sqlplus / as sysdba 
select version from v$instance; 

Stop the golden gate processes.

$cd /home/oracle/ggs 
$export LD_LIBRARY_PATH=$ORACLE_HOME/lib 
$./ggsci 
$GGSCI> info all 
$GGSCI> stop mgr 
$GGSCI> stop * 
$GGSCI> info all 


Standby

Oracle recommends patching standby sites first, for the purpose of applying and validating Oracle patches in rolling fashion with minimal risk to the primary database. This ordering may not be beneficial when the patch has been installed in other Oracle software homes without issue. The instructions in this document do not start the physical standby prior to starting the primary database.

References:

    How do you apply a Patchset,PSU or CPU in a Data Guard Physical Standby configuration (Doc ID 278641.1)
    Mixed Oracle Version support with Data Guard Redo Transport Services (Doc ID 785347.1)
    Oracle Patch Assurance - Data Guard Standby-First Patch Apply (Doc ID 1265700.1)

Determine the archive destinations configured for Dataguard by logging into the source database and running the following:

sqlplus / as sysdba 
show parameter dest 

Identify the dataguard destinations. They will have "SERVICE=<sid>” defined as a value.
Example

 log_archive_dest_2 string SERVICE=p724a LGWR ASYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLES) DB_UNIQUE_NAME=p724a 


Disable the destination used to ship archives from the primary to the standby site using sqlplus.

export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<primary db> 
$ORACLE_HOME/bin/sqlplus / as sysdba 
SQL> alter system set log_archive_dest_state_<2,3,…>=defer scope=both sid='*' 
SQL> exit 


Shutdown Standby databases, when patching software on the standby server.

Determine if standby is using active data guard or non-active data guard. This information will be required when starting the database.

Note:

There is a substantial cost to active data guard.

ssh <standby server> 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<standby db> 
$ORACLE_HOME/bin/sqlplus / as sysdba 
SQL> select open_mode from v$database; 
OPEN_MODE 
-------------------- 
READ ONLY WITH APPLY (Active Dataguard) 
OR 
MOUNTED (Non-active Dataguard) 


Determine if standby is using real time apply. All standby databases used for the 724Access ReadOnly solution should be using real time apply. Standby databases used for Disaster Recovery should not be using real time apply. This information will be required when starting the database.

ssh <standby server> 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<standby db> 
$ORACLE_HOME/bin/sqlplus / as sysdba 
SQL> select dest_name, recovery_mode from v$archive_dest_status where recovery_mode!='IDLE'; 
DEST_NAME RECOVERY_MODE 
------------------------- ----------------------- 
LOG_ARCHIVE_DEST_2 MANAGED REAL TIME APPLY 
LOG_ARCHIVE_DEST_3 MANAGED 


Shutdown the standby database.

export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<standby db> 
$ORACLE_HOME/bin/sqlplus / as sysdba 
SQL> alter database recover managed standby database cancel; 
SQL> shutdown immediate; 
SQL> exit 


Stop RDBMS instances that are running on node to be patched

Shutdown all Oracle instances on the local node that are using any Oracle Home that will be patched, or any RAC database instances (since they are using GRID), or any database instances using ASM (since "opatch auto" will stop GRID, which includes ASM and the Listener). Any Instances outside of GRID control will have to be shutdown manually.

Note

The "auto" option of the opatch utility will stop and start any database instances associated with the Oracle database server software home, if it is being patched. The database instances would normally be stopped after using "opatch auto", when there are additional patches to be applied to the database server software, as there are in this case. Since there are additional patches to be applied, the database instances associated with the database server home are being stopped in advance.

Note

Adjust the following commands as needed for the current environment.

 ps -ef | grep "pmon" 


Execute the following only for instances under CRS control

su - oracle 
whoami ### should be oracle 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 


GRID Clusterware

Note

Databases with only one instance, that exist on the current server where patches are being applied, will need to be stopped (i.e. admin or databases in a single-node cluster).  A rolling downtime is not possible for databases with a single instance.



Shutdown database instances

 $ORACLE_HOME/bin/srvctl stop instance -d <db_name> -n <node_name> 

Disable database instances

$ORACLE_HOME/bin/srvctl disable database -d <db_unique_name> [-n <node_name>] 
OR 
$ORACLE_HOME/bin/srvctl disable instance -d <db_unique_name> -i "<inst_name_list>" 



GRID Restart

Shutdown databases

 $ORACLE_HOME/bin/srvctl stop database -d <db_unique_name> [-o <stop_options>] [-f] 

Disable databases

 $ORACLE_HOME/bin/srvctl disable database -d <db_unique_name> 


Database Not Controlled by CRS

Shutdown any other instances that may be running outside of CRS control:

ps -ef | grep pmon 
export ORACLE_SID=<oracle_sid> 
export ORACLE_HOME=<oracle_home> 
sqlplus / as sysdba 
SQL> shutdown immediate; 
exit 


Verify instances/databases are shutdown

 ps –ef | grep "pmon" |grep –v grep 


Stop and Disable TFA

If TFA is active, it will need to be stopped prior to patching the Oracle Grid Infrastructure software. TFA has files open in <grid home>/lib and <grid home>jdk.

TFA should also be disabled, since two patches will be applied to the GRID home and the command "<grid home>/crs/install/rootcrs.pl -patch", that is executed by "opatch auto" will start TFA unless it is disabled.
Examples

 # su - root 
# /u01/grid/oracle/product/11.2.0.4/grid/bin/tfactl print status 

.-----------------------------------------------------------------------------------------------. 
| Host | Status of TFA | PID | Port | Version | Build ID | Inventory Status | 
+------+---------------+----------+------+------------+----------------------+------------------+ 
| node1| RUNNING | 6422664 | 5000 | 12.1.2.4.2 | 12124220150629072212 | COMPLETE | 
'------+---------------+----------+------+------------+----------------------+------------------' 

# /u01/grid/oracle/product/11.2.0.4/grid/bin/tfactl stop 
Stopping TFA 
TFA is running - Will wait 5 seconds (up to 3 times) 
TFA is running - Will wait 5 seconds (up to 3 times) 
TFA is running - Will wait 5 seconds (up to 3 times) 
TFAmain Force Stopped Successfully 
Killing TFA running with pid 6422664 
. . . 
Successfully stopped TFA.. 

# /u01/grid/oracle/product/11.2.0.4/grid/bin/tfactl disable 
TFA autostart has been disabled .. 

# /u01/grid/oracle/product/11.2.0.4/grid/bin/tfactl print status 
TFA-00002 : Oracle Trace File Analyzer (TFA) is not running 


AIX ONLY

Execute the slibclean executable to unload any unused libraries from the AIX memory. Use "sudo" if running the following commands as the oracle user, otherwise run as the root user.
Examples

su - root
/usr/sbin/slibclean 

Note

The current release of opatch (i.e. 11.2.0.3.31) will execute /usr/sbin/slibclean when executing "opatch auto".



Check for Open Files

All files in the RDBMS or CLIENT ORACLE_HOMEs that you intend to patch on this server should be closed. The "opatch auto" command requires GRID to be started, so the GRID files will be open at this time. The "opatch auto" command will stop and start GRID. TFA should not be running from the GRID home.

If the utility lsof is installed, it may be used to determine if there are open files. The lsof utility might only be installed when Linux is installed. If lsof is not available, use an available utility (e.g. fuser) to continue.
Examples

su - root
lsof | grep -e COMMAND -e /u01/oracle/product/11.2.0.4/db
lsof | grep -e COMMAND -e /u01/oracle/product/11.2.0.4/client
lsof | grep -e COMMAND -e /u01/oracle/product/11.2.0.4/instantclient_11_2 


Ensure no files are running from ACFS mounts

In environments where ACFS is configured and ACFS mounts are in use, ensure that no files in the ACFS mount are running in memory. Stop any processes that may be using files from this mount point.
Examples

su - root
lsof | grep -e COMMAND -e /u00

Note

If this step is missed, OPatch auto may fail with messages similar to the following if files from the ACFS mount are in use when patching Oracle Grid.
[client(93589)]CRS-10001:09-Jan-20 10:56 ACFS-9253: Failed to unmount mount point '/u00/oracle/product/wallet'.  Mount point likely in use.
[client(93591)]CRS-10001:09-Jan-20 10:56 ACFS-9254: Manual intervention is required.
[client(93612)]CRS-10001:09-Jan-20 10:56 ACFS-9153: Program 'vi test.txt' with OS process ID '57526' is using mount point '/u00/oracle/product/wallet'.
[client(93622)]CRS-10001:09-Jan-20 10:56 ACFS-9153: Program 'vi test.txt' with OS process ID '57526' is using mount point '/u00/oracle/product/wallet'.
[client(93624)]CRS-10001:09-Jan-20 10:56 ACFS-9252: The following process IDs have open references on mount point '/u00/oracle/product/wallet':
[client(93626)]CRS-10001:57526 57394
[client(93628)]CRS-10001:09-Jan-20 10:56 ACFS-9253: Failed to unmount mount point '/u00/oracle/product/wallet'.  Mount point likely in use.
[client(93630)]CRS-10001:09-Jan-20 10:56 ACFS-9254: Manual intervention is required.
[client(93651)]CRS-10001:09-Jan-20 10:56 ACFS-9153: Program 'vi test.txt' with OS process ID '57526' is using mount point '/u00/oracle/product/wallet'.


Unset Link Paths

Opatch may fail with errors like "/usr/ccs/bin/make -f ....ld: Can't find library for ...." if PATH variables used by ld are set.

Note

If this step is missed for the GRID software, it is very likely that the -nocrsstop option will be required with /u01/grid/oracle/product/11.2.0.4/grid/crs/install/rootcrs.pl -unlock, in order to use /u01/grid/oracle/product/11.2.0.4/grid/.patch_storage/NApply/<date>make.txt or /u01/grid/oracle/product/11.2.0.4/grid/bin/relink to fix GRID and return to a point where the patch may be applied. This is not the full process. It is only a pointer.

Unset the following environment variables for the current process prior to deinstalling or installing any patches.

LINUX: unset LIBRARY_PATH 
AIX: unset LIBPATH 

ROLLBACK Conflicting Patches in the DB home
For RDBMS homes with 11.2.0.4.220418

su - oracle

#Unset Link Paths

export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
$ORACLE_HOME/OPatch/opatch rollback -id 33921506 -silent -local  #ALL UNIX #Newer patch 34903594

For RDBMS homes with 11.2.0.4.220719

su - oracle

#Unset Link Paths

export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
$ORACLE_HOME/OPatch/opatch rollback -id 33921506 -silent -local  #ALL UNIX #Newer patch 34903594


Apply GI PSU to GRID and DB homes

Note

Additional steps may be required for clusters configured with HP ServiceGuard. Review the following for details. Patching Oracle 11g CRS or GRID with HP-UX Serviceguard


Versions of opatch prior to the current version (i.e. 11.2.0.3.6) would fail if there were any databases registered with GRID that were not the current release being patched. In this case, the -oh option was required to patch each 11.2 GRID and RDBMS ORACLE HOME. Opatch release 11.2.0.3.6 may also encounter this error.

Note

opatch auto may fail with an error similar to the following example, if a pre 11.2 database exists in the OCR.

<date>: Starting Clusterware Patch Setup 
Using configuration parameter file: /u01/grid/oracle/product/11.2.0.3/grid/crs/install/crsconfig_params 
The opatch minimum version check for patch ././14275572/custom/server/14275572 failed for /u01/oracle/product/11.1.0.7/db 
The opatch minimum version check for patch ././14275605 failed for /u01/oracle/product/11.1.0.7/db 
Opatch version check failed for oracle home /u01/oracle/product/11.1.0.7/db 
Opatch version check failed 
update the opatch version for the failed homes and retry 


If no database using release 11.2.0.4 is registered with GRID, the -oh option will be needed. In this case, the GRID and DB homes must be patched separately.  GRID and DB may be patched together, by using a comma delimited list of Oracle homes to patch,  or separately when using the -oh option.

-oh Database/Clusterware home locations 

comma_delimited_list_of_oralcehomes_to_patch 
The default is all applicable Oracle Homes including 
the clusterware home. Use this option to patch RDBMS homes where 
no database is registered or any specific database home or 
clusterware home. 

Example: 
opatch auto /tmp/patchdir -oh <oracle_home1_path,oracle_home2_path> 



If the Oracle database server software will be patched, based on the command options, related database resources in the OCR may be online or offline when "opatch auto" is executed.

If it is necessary to patch the GRID home while the GRID software is shutdown, the -och option is required. The -och and -oh options cannot be used at the same time.

-och Grid infrastructure home location 
absolute path of crs home location. This is only used 
to patch Clusterware home when the clusterware stack is down 

Example: 
opatch auto /tmp/patchdir -och <oracle_gridhome_path> 


Patch GRID and DB Homes Together

Note

Use the ocm.rsp file that was found or created in a previous step.

 su - root 


#Unset Link Paths for the current process prior to deinstalling or installing any patches.

OPatch 11.2.0.3.37

OPatch 11.2.0.3.37 is required to install the October 2022 PSU (Patch 34536853: GRID INFRASTRUCTURE PATCH SET UPDATE 11.2.0.4.221018)

Doc ID 2468874.1

The "opatch auto" invokes the apply scripts as "su <db-user> -c <opatch-napply-cmd-line>", but because the user that issues "opatch auto" is root, issuing su to run the "pre" script does not change the login user. 

export USER=oracle
export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
cd <stage> 
$ORACLE_HOME/OPatch/opatch auto ./gi_psu/34536853 -force_conflict -norestart -ocmrf <path>/ocm.rsp


Verify Each Patch was Applied 

A successful patch apply for GRID will show the following results:

Example: Starting from 11.2.0.4.220719

patch ./gi_psu/34536853/32758914  apply successful for home  /u01/grid/oracle/product/11.2.0.4/grid
patch ./gi_psu/34536853/34386237  apply successful for home  /u01/grid/oracle/product/11.2.0.4/grid


A successful patch apply for RDBMS will show the following results:

patch ./gi_psu/34536853/34386237  apply successful for home  /u01/oracle/product/11.2.0.4/db

Apply additional patches to GRID HOME 

 su - root 

Grid Clusterware Environments: Run rootcrs.pl -unlock

##RAC Environments Only

export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/crs/install/rootcrs.pl -unlock 

Grid Restart Environments: Run roothas.pl -unlock

##GRID Restart Environments only 

export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/crs/install/roothas.pl -unlock 


Apply Patches 18633374 & 34903594

su - oracle

#Unset Link Paths for the current process prior to deinstalling or installing any patches.


export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid
cd <stage>
$ORACLE_HOME/OPatch/opatch apply ./18633374 -silent -local (If starting from 11.2.0.4.220419)
$ORACLE_HOME/OPatch/opatch apply ./34903594 -silent -local

 su - root 

Grid Clusterware Environments: Run rootcrs.pl -patch

##RAC Environments Only

export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/crs/install/rootcrs.pl -patch

Grid Restart Environments: Run roothas.pl -patch

##GRID Restart Environments only 

export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/crs/install/roothas.pl -patch

Patch GRID and DB Homes Separately

Note

Use the ocm.rsp file that was found or created in a previous step.
Apply patches to the GRID HOME: 

 su - root 

#Unset Link Paths for the current process prior to deinstalling or installing any patches.

OPatch 11.2.0.3.37

OPatch 11.2.0.3.37 is required to install the October 2022 PSU (Patch 34536853: GRID INFRASTRUCTURE PATCH SET UPDATE 11.2.0.4.221018)

Doc ID 2468874.1

The "opatch auto" invokes the apply scripts as "su <db-user> -c <opatch-napply-cmd-line>", but because the user that issues "opatch auto" is root, issuing su to run the "pre" script does not change the login user. 

export USER=oracle
export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
cd <stage> 
$ORACLE_HOME/OPatch/opatch auto ./gi_psu/34536853 -force_conflict -norestart -oh $ORACLE_HOME -ocmrf <path>/ocm.rsp 


Verify Each Patch was Applied 

A successful patch apply for GRID will show the following results:

Example: Starting from 11.2.0.4.220419

patch ./gi_psu/34536853/32758914  apply successful for home  /u01/grid/oracle/product/11.2.0.4/grid
patch ./gi_psu/34536853/34386237  apply successful for home  /u01/grid/oracle/product/11.2.0.4/grid


Apply additional patches to GRID HOME 

 su - root 

Grid Clusterware Environments: Run rootcrs.pl -unlock

##RAC Environments Only

export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/crs/install/rootcrs.pl -unlock 

Grid Restart Environments: Run roothas.pl -unlock

##GRID Restart Environments only 

export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/crs/install/roothas.pl -unlock 


Apply Patches 18633374 & 34903594

su - oracle

#Unset Link Paths for the current process prior to deinstalling or installing any patches.


export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid
cd <stage>
$ORACLE_HOME/OPatch/opatch apply ./18633374 -silent -local (If starting from 11.2.0.4.220419)
$ORACLE_HOME/OPatch/opatch apply ./34903594 -silent -local

 su - root 

Grid Clusterware Environments: Run rootcrs.pl -patch

##RAC Environments Only

export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/crs/install/rootcrs.pl -patch

Grid Restart Environments: Run roothas.pl -patch

##GRID Restart Environments only 

export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/crs/install/roothas.pl -patch


Apply patches to the DB HOME: 

 su - root 

#Unset Link Paths for the current process prior to deinstalling or installing any patches.

OPatch 11.2.0.3.37

OPatch 11.2.0.3.37 is required to install the October 2022 PSU (Patch 34536853: GRID INFRASTRUCTURE PATCH SET UPDATE 11.2.0.4.221018)

export USER=oracle
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
cd <stage> 
$ORACLE_HOME/OPatch/opatch auto ./gi_psu/34536853 -force_conflict -oh $ORACLE_HOME -ocmrf <path>/ocm.rsp 


Verify Each Patch was Applied

A successful patch apply for RDBMS will show the following results:

patch ./gi_psu/34536853/34386237  apply successful for home  /u01/oracle/product/11.2.0.4/db


Log Files

The auto option of opatch will create many log files in each software home and the central inventory directory. These log files can be used to monitor progress or to investigate failures.
Examples

/u01/grid/oracle/product/11.2.0.4/grid/cfgtoollogs/opatchauto<date time>.cfg.log 
/u01/grid/oracle/product/11.2.0.4/grid/cfgtoollogs/opatchauto<date time>.log 
/u01/grid/oracle/product/11.2.0.4/grid/cfgtoollogs/opatchauto<date time>.report.log 

/u01/grid/oracle/product/11.2.0.4/grid/cfgtoollogs/opatch/opatch<date time>_1.log 

/u01/oracle/product/11.2.0.4/db/cfgtoollogs/opatch/opatch<date time>_1.log 

/u01/oracle/product/oraInventory/logs/OPatch<date time>.log 

Commands are added to opatchauto<date time>.report.log as they are executed. This file can be used to monitor the progress of the patch apply.
Apply additional RDBMS patches
Starting with Database Patch Set Update 11.2.0.4.220419

 su - oracle

#Unset Link Paths for the current process prior to deinstalling or installing any patches.

whoami #Should be oracle
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
cd <stage>
$ORACLE_HOME/OPatch/opatch apply ./34903594 -silent -local

Starting with Database Patch Set Update 11.2.0.4.220719

whoami #Should be oracle
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
cd <stage>
$ORACLE_HOME/OPatch/opatch apply ./34903594 -silent -local


Verify Expected Patches are Installed


There are some platform-specific exceptions to be aware of (i.e. 19692824). Patch 30783890 "Oracle JavaVM Component 11.2.0.4.200414 Database PSU (Apr2020)" is not included in the list of expected patches.

DB:

 su - oracle 
#export inventories to variables 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export oh_inv=`$ORACLE_HOME/OPatch/opatch lsinventory -oh $ORACLE_HOME` 
#these patches should be installed
[[ `uname` = "AIX" ]] && export PLIST="34903594 20677396 17339455 18353157 22733141 33926467 20856290 31779117 30761092 20877677 17982825 18424230 18608261 19282021 20613405 20675347 23727132 24602466 21293453 28620376 23572963 18795105 31212137 21372829 28402823 20111285 19497286 24838599 33856477 32361571 17031322 19277336 19306797 19440386 19563715 20647412 24010393 26744595 29600521 32108625 32109594 32758914 34386237" 
[[ `uname` = "Linux" ]] && export PLIST="34903594 20677396 17339455 18353157 22733141 33926467 20856290 18546587 18608261 19282021 20613405 23727132 24602466 21293453 31779117 28620376 18795105 31212137 21372829 20111285 19497286 24838599 33856477 28402823 32361571 17031322 19277336 19306797 19440386 19563715 20647412 24010393 26744595 29600521 32108625 32758914 34386237"
for patch in ${PLIST};
do 
if [ `echo $oh_inv | grep -e $patch | grep -e applied | wc -l` = 1 ]; 
then 
echo $patch installed in ORACLE_HOME.; 
else 
echo $patch NOT INSTALLED in ORACLE_HOME.; 
fi 
done 

20677396 installed in ORACLE_HOME.
17339455 installed in ORACLE_HOME.
18353157 installed in ORACLE_HOME.
22733141 installed in ORACLE_HOME.
33926467 installed in ORACLE_HOME.
20856290 installed in ORACLE_HOME.
18546587 installed in ORACLE_HOME.
18608261 installed in ORACLE_HOME.
19282021 installed in ORACLE_HOME.
20613405 installed in ORACLE_HOME.
23727132 installed in ORACLE_HOME.
24602466 installed in ORACLE_HOME.
21293453 installed in ORACLE_HOME.
33921506 installed in ORACLE_HOME.
31779117 installed in ORACLE_HOME.
28620376 installed in ORACLE_HOME.
18795105 installed in ORACLE_HOME.
31212137 installed in ORACLE_HOME.
21372829 installed in ORACLE_HOME.
20111285 installed in ORACLE_HOME.
19497286 installed in ORACLE_HOME.
24838599 installed in ORACLE_HOME.
33856477 installed in ORACLE_HOME.
28402823 installed in ORACLE_HOME.
32361571 installed in ORACLE_HOME.
17031322 installed in ORACLE_HOME.
19277336 installed in ORACLE_HOME.
19306797 installed in ORACLE_HOME.
19440386 installed in ORACLE_HOME.
19563715 installed in ORACLE_HOME.
20647412 installed in ORACLE_HOME.
24010393 installed in ORACLE_HOME.
26744595 installed in ORACLE_HOME.
29600521 installed in ORACLE_HOME.
32108625 installed in ORACLE_HOME.
32758914 installed in ORACLE_HOME.
34057724 installed in ORACLE_HOME.


GRID:

su - oracle 
#export inventories to variables 
export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
export oh_inv=`$ORACLE_HOME/OPatch/opatch lsinventory -oh $ORACLE_HOME` 
#these patches should be installed 
[[ `uname` = "AIX" ]] && export PLIST="34903594 23727132 24413809 18633374 32109594 33112794 34386237 33184740" 
[[ `uname` = "Linux" ]] && export PLIST="34903594 23727132 24413809 18633374 33112794 34386237 33183534"
for patch in ${PLIST}; 
do 
if [ `echo $oh_inv | grep -e $patch | grep -e applied | wc -l` = 1 ]; 
then 
echo $patch installed in ORACLE_HOME.; 
else 
echo $patch NOT INSTALLED in ORACLE_HOME.; 
fi 
done 

23727132 installed in ORACLE_HOME.
24413809 installed in ORACLE_HOME.
18633374 installed in ORACLE_HOME.
33112794 installed in ORACLE_HOME.
34386237 installed in ORACLE_HOME.
33183534 installed in ORACLE_HOME.


Reset Backup Job Permissions

Executing "relink all" resets permission and ownership of files like extjob, jssu.  The change of ownership/permission for extjob will cause external jobs to fail with permission error. (Doc ID 1555453.1)

Patching log will display the message below.

Stderr output:

chmod: changing permissions of `/u01/oracle/product/11.2.0.4/db/bin/extjobO': Operation not permitted

make: [iextjob] Error 1 (ignored)

Execute the following commands to update the permission only for DB Home.

su - root


export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db

# chown root $ORACLE_HOME/bin/oradism
# chmod 4750 $ORACLE_HOME/bin/oradism

# chown root $ORACLE_HOME/bin/extjob
# chmod 4750 $ORACLE_HOME/bin/extjob

# chown root $ORACLE_HOME/rdbms/admin/externaljob.ora
# chmod 640 $ORACLE_HOME/rdbms/admin/externaljob.ora

# chown root $ORACLE_HOME/bin/jssu
# chmod 4750 $ORACLE_HOME/bin/jssu

# chown root $ORACLE_HOME/bin/nmb
# chmod 4710 $ORACLE_HOME/bin/nmb

# chown root $ORACLE_HOME/bin/nmhs
# chmod 4710 $ORACLE_HOME/bin/nmhs

# chown root $ORACLE_HOME/bin/nmo
# chmod 4710 $ORACLE_HOME/bin/nmo


Prepare to reboot (Linux Only)

This step only applies to a node that hosts an Oracle database instance. The Linux server that hosts the Oracle database does not need to be booted, if the database parameter use_large_pages is set according to the standards. A boot may eventually be needed, if a database cannot start due to a lack of contiguous huge pages.

Note

For AIX or HPUX, skip to the next section: "Oracle Application Startup".


Shutdown all GRID/CRS resources


GRID Clusterware

su - root 
export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/bin/crsctl stop crs 


GRID Restart

su - {root|oracle} 
export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$ORACLE_HOME/bin/crsctl stop has 


Reboot DB node


 
su - root 
sync; sync; sync; shutdown -r now 


Oracle Application Startup


Start RDBMS instances, ASM instance, and listeners that were running on node that was patched. Startup all Oracle instances and listeners on the local node, if they are not already started. Instances and listeners outside of GRID control will have to be started manually.

Note

Adjust the following commands as needed for the current environment.


GRID Clusterware


Note

Databases with only one instance, that exist on the current server where patches are being applied, will need to be started (i.e. admin or databases in a single-node cluster).  A rolling downtime is not possible for databases with a single instance.

 
su - oracle 
whoami ### should be oracle 
export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$GRID_HOME/bin/crsctl stat res -t 

$ORACLE_HOME/bin/srvctl start listener -n <node_name> 
$ORACLE_HOME/bin/srvctl start asm -n <node_name> 

export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
$ORACLE_HOME/bin/srvctl enable database -d <db_unique_name> [-n <node_name>] 
OR 
$ORACLE_HOME/bin/srvctl enable instance -d <db_unique_name> -i "<inst_name_list>" 

$ORACLE_HOME/bin/srvctl start instance -d <db_name> -n <node_name> 

GRID Restart

 
su - oracle 
whoami ### should be oracle 
export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$GRID_HOME/bin/crsctl stat res -t 

$ORACLE_HOME/bin/srvctl start listener [-l <lsnr_name>] 
$ORACLE_HOME/bin/srvctl start asm [-o <start_options>] 

export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
$ORACLE_HOME/bin/srvctl enable database -d <db_unique_name> 
$ORACLE_HOME/bin/srvctl start database -d <db_unique_name> [-o <start_options>] 


Database Not Controlled by CRS

Start any other instances that may be running outside of CRS control:

 
ps -ef | grep pmon 
export ORACLE_SID=<oracle_sid> 
export ORACLE_HOME=<oracle_home> 
sqlplus / as sysdba 
SQL> startup 
exit 

Note

This does not apply to a standby database. Do not start the standby database now.



If down, start Patrol

 
su - patrol 
fpat #check patrol 
spat #start patrol 



If down, start OEM Agent

 
su - oracle 
statusAgent 
startAgent 


Start Golden Gate (if necessary):

Enable Auto-Start for Golden Gate, if it was configured.

vi /atg/dr/DR_ENV_<Environment name>
AUTO_START_MGR="TRUE" 

/atg/dr/<environment name>/v5.2/bin/dr_menu.ksh
Enter 2 for MAINTENANCE OPTIONS:
Enter 1 for PUSH ENVIRONMENT FILE TO ALL NODES:


Start Golden Gate on the Target DB node to start all replicate processes and on the Source DB node to start all extract and pump processes.

 
$cd /home/oracle/ggs 
$export LD_LIBRARY_PATH=$ORACLE_HOME/lib 
$./ggsci 
$GGSCI> info all 
$GGSCI> start mgr 
$GGSCI> start * 
$GGSCI> info all 


Verify the database, ASM, and listener are running

 
ps –ef | grep "pmon" |grep –v grep 
ps –ef | grep "lsnr" |grep –v grep 
ps –ef | grep 11.2.0.4 |grep –v grep 


Verify that the relocated VIP is running on the correct node

 
export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid 
$GRID_HOME/bin/crsctl stat res -t 


Verify any instances that were started are open and accepting connections

 
$GRID_HOME/bin/lsnrctl status 

export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<sid> 
$ORACLE_HOME/bin/sqlplus / as sysdba 
select * from v$instance; 
select count(*), username from v$session group by username; 


Verify all database instances are running inside hugepages (Linux Only).

This will probably not be valid for a standby database, since it will probably not be started during a reboot.

 
su - root 
/usr/local/bin/hugepages.sh --info 



Start application servers, when using a single DB server.

Start all application servers for the domain.

 su - d_<domain> 
scp 
Scp> start -all 



Start the environment, after applying the Database PSU to the Oracle client software on an application host/node.

 
su - root 
newgrp - d_<env> 
-env common,$environment -domain $environment -verbose 
envset $environment 
mbs -dom $environment 
scp 
scp> start -all 
esm cycle 



Enable and Start TFA

If TFA was stopped and disabled earlier, then enable and start TFA at this time.
Examples

 
# su - root 
# /u01/grid/oracle/product/11.2.0.4/grid/bin/tfactl enable 
TFA autostart has been enabled .. 

# /u01/grid/oracle/product/11.2.0.4/grid/bin/tfactl start 
Starting TFA.. 
Waiting up to 100 seconds for TFA to be started.. 
. . . . . 
. . . . . 
. . . . . 
. . . . . 
. . . . . 
. . . . . 
. . . . . 
Successfully started TFA Process.. 
. . . . . 
TFA Started and listening for commands 

# /u01/grid/oracle/product/11.2.0.4/grid/bin/tfactl print status 

.----------------------------------------------------------------------------------------------.
| Host   | Status of TFA | PID   | Port | Version    | Build ID             | Inventory Status |
+--------+---------------+-------+------+------------+----------------------+------------------+
| node1  | RUNNING       | 26686 | 5000 | 12.1.2.7.0 | 12127020160304140533 | COMPLETE         |
'--------+---------------+-------+------+------------+----------------------+------------------'

Repeat for Remaining Nodes in a Cluster

Continue applying the GI PSU to each GRID and RDBMS home on each node in the Oracle GRID Cluster (one node at a time) until all nodes have been updated, or continue applying the DB PSU to each client home on each node in the application cluster.

Note

Verify that all Oracle database instances on the local node have been restarted before proceeding to the next cluster node.
GI PSU Post Installation

Note

The steps that follow should only be executed after all Oracle 11.2.0.4 homes on all nodes of the Oracle GRID Cluster have been successfully patched.
Execute Catbundle

Once all RDBMS homes for the primary and standby databases have been patched, execute the post SQL steps.
In a RAC environment this may be performed with one or more open instances. Do not execute in STANDBY databases. This will be performed through redo apply at the Standby Site.
Catbundle must be executed once for each database that uses the RDBMS home where the Database PSU was applied.  

su - oracle 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<sid> 
$ORACLE_HOME/bin/sqlplus / as sysdba 
@?/rdbms/admin/catbundle.sql psu apply 
exit 


After patching the database home, check with the ClientOps team to verify if any databases on this node have nightly auto-refresh configurations.  If any of the databases do have nightly auto-refresh configurations, then update the custom.sql file for that nightly refresh to add the post apply SQL scripts below:
@?/rdbms/admin/catbundle.sql psu apply


Check the catbundle log file for errors.

 
grep -e ^ORA- -e ^PLS- <log file> 

Example (Linux)

 

grep -B3 -e ^ORA- -e ^PLS- /u01/oracle/product/cfgtoollogs/catbundle/catbundle_PSU_CERT_APPLY_2015Dec08_15_44_03.log 


The following errors from catbundle may be ignored, when javavm is not installed or is not valid. Javavm should not be installed in a environment. The messages are related to patch 19282021 "ORACLE JAVAVM COMPONENT 11.2.0.4.1 DATABASE PSU (OCT2014)".
Example errors

 
initjvmaux.drop_sros(); 
* 
ERROR at line 3: 
ORA-06550: line 3, column 5: 
PLS-00201: identifier 'INITJVMAUX.DROP_SROS' must be declared 
ORA-06550: line 3, column 5: 
PL/SQL: Statement ignored 
ORA-06550: line 15, column 5: 
PLS-00201: identifier 'INITJVMAUX.VALIDATE_JAVAVM' must be declared 
ORA-06550: line 15, column 5: 


The following errors for Log Miner and Golden Gate objects may be ignored. They do not effect Log Miner. They effect Golden Gate Integrated Extract.  uses the Classic Extract, so the errors may be ignored in a environment.

 
create or replace type SYSTEM.LOGMNR$TAB_GG_REC wrapped 
* 
ERROR at line 1: 
ORA-02303: cannot drop or replace a type with type or table dependents 
-- 
create or replace type SYSTEM.LOGMNR$COL_GG_REC wrapped 
* 
ERROR at line 1: 
ORA-02303: cannot drop or replace a type with type or table dependents 
-- 
create or replace type SYSTEM.LOGMNR$SEQ_GG_REC wrapped 
* 
ERROR at line 1: 
ORA-02303: cannot drop or replace a type with type or table dependents 
-- 
create or replace type SYSTEM.LOGMNR$KEY_GG_REC wrapped 
* 
ERROR at line 1: 
ORA-02303: cannot drop or replace a type with type or table dependents 
-- 
CREATE TYPE SYSTEM.LOGMNR$TAB_GG_RECS AS TABLE OF SYSTEM.LOGMNR$TAB_GG_REC; 
* 
ERROR at line 1: 
ORA-00955: name is already used by an existing object 
-- 
CREATE TYPE SYSTEM.LOGMNR$COL_GG_RECS AS TABLE OF SYSTEM.LOGMNR$COL_GG_REC; 
* 
ERROR at line 1: 
ORA-00955: name is already used by an existing object 
-- 
CREATE TYPE SYSTEM.LOGMNR$SEQ_GG_RECS AS TABLE OF SYSTEM.LOGMNR$SEQ_GG_REC; 
* 
ERROR at line 1: 
ORA-00955: name is already used by an existing object 
-- 
CREATE TYPE SYSTEM.LOGMNR$KEY_GG_RECS AS TABLE OF SYSTEM.LOGMNR$KEY_GG_REC; 
* 
ERROR at line 1: 
ORA-00955: name is already used by an existing object 



Verify registry$history

Verify registry$history has been updated with the current Patch Set Update.  If it has not, continue with the remainder of the process and open a service request with Oracle support to investigate the issue with registry$history.

su - oracle 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<sid> 
$ORACLE_HOME/bin/sqlplus / as sysdba
Set linesize 132
col ACTION_TIME format a50
col COMMENTS format a50
select ACTION,ACTION_TIME,COMMENTS from registry$history;
exit



Example Query Results

ACTION                         ACTION_TIME                                        COMMENTS
------------------------------ -------------------------------------------------- --------------------------------------------------
APPLY                          20-OCT-21 01.54.47.517455 PM                       PSU 11.2.0.4.211019
jvmpsu.sql                     21-JAN-22 12.46.33.596582 PM                       APPLIED jvmpsu.sql
APPLY                          21-JAN-22 12.46.33.633409 PM                       PSU 11.2.0.4.220118
jvmpsu.sql                     28-APR-22 03.24.47.540292 PM                       APPLIED jvmpsu.sql
APPLY                          28-APR-22 03.24.47.576708 PM                       PSU 11.2.0.4.220419
jvmpsu.sql                     21-JUL-22 12.37.08.264156 PM                       APPLIED jvmpsu.sql
APPLY                          21-JUL-22 12.37.08.707579 PM                       PSU 11.2.0.4.220719
jvmpsu.sql                     07-NOV-22 05.02.30.216640 PM                       APPLIED jvmpsu.sql
APPLY                          07-NOV-22 05.02.30.250777 PM                       PSU 11.2.0.4.221018

31 rows selected.  

Compare & Recompile Invalid Objects

Any databases that have invalid objects after the execution of catbundle/postsql should have utlrp.sql run to revalidate those objects.

Check the invalid objects after the PSU and one-off patch installation. 

Example

# As Oracle
 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
export ORACLE_SID=<database_sid>
 
$ORACLE_HOME/bin/sqlplus / as sysdba


spool invalid_object_count_post.log;
set lines 132
set pages 100
column owner format a30;
column object_name format a60;
select owner, object_name, object_type from dba_objects where status != 'VALID' ORDER BY 1,2,3;

exit

$ diff invalid_object_name_pre.log invalid_object_name_post.log


If invalid objects exist, especially Oracle maintained objects, execute utlrp for all Oracle database instances.

export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
export ORACLE_SID=<database_sid>
 
$ORACLE_HOME/bin/sqlplus / as sysdba

@?/rdbms/admin/utlrp.sql 

Check for invalid objects again after utlrp has been executed.

If any non-Oracle maintained (i.e. Millennium) objects are invalid after the post sql tasks, that were not invalid before, contact the object owners (i.e. Solution Works) to correct the issue.

If any Oracle maintained objects are invalid after the post sql tasks, notify an Oracle database support group.
Upgrade Oracle Recovery Manager Catalog


If you are using the Oracle Recovery Manager, the catalog needs to be upgraded.
Enter the following command to upgrade it:

$ rman catalog username/password@alias 
RMAN> UPGRADE CATALOG; 
RMAN> UPGRADE CATALOG; 


Restart Standby


Start the standby database after the primary has been patched, including the execution of catbundle.

Re-enable log shipping to the Standby Site.

 
su - oracle 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<primary db> 
sqlplus / as sysdba 
SQL> alter system set log_archive_dest_state_<2,3,...>=enable scope=both sid='*' 



Log on to DR standby database and start up dataguard.

 
su - oracle 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<dr standby> 
sqlplus / as sysdba 
sql> startup nomount 
sql> alter database mount standby database; 
sql> alter database recover managed standby database disconnect; 
sql> exit 


Log on to 724 standby database and start up dataguard. Use the correct commands, based on whether Active Dataguard is used or not and whether real time apply is used or not. Do not use Active Dataguard unless the necessary licenses have been acquired.

 
su - oracle 
export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db 
export ORACLE_SID=<724 standby> 
sql> STARTUP MOUNT; 

#Start Non-Active Dataguard Recovery and real time apply 
sql> alter database recover managed standby database using current logfile disconnect; 

#Start Active Dataguard Recovery and real time apply 
sql> ALTER DATABASE OPEN READ ONLY; 
sql> alter database recover managed standby database using current logfile disconnect; 



Verify the standby database instance is running inside hugepages (Linux Only):

 
su - root 
/usr/local/bin/hugepages.sh --info 


Risks

GRID, or the database, or the application servers will not start.
Criteria for Success

The patches exist in the central inventory. See section #Verify Expected Patches are Installed.
Backout Plan

Follow the rollback instructions in the README file for each patch. The README file exists in the sub directory of the staging directory for each patch that was unzipped. Install any patches that were rolled back by the installation of any of the patches