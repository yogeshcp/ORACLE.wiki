
 Table of Contents

    Overview
        Prerequisites
        Preupgrade Steps
            Back Up the Configuration File
            Install New Version of OPatch (6880880)
            Extract the Oracle Cumulative PSU
            Perform PSU Prechecks
            Prepare the System for Upgrade
    Install the Oracle Critical Patch
    Verify Patch Installation
    Restart the Oracle Database
    Log in as an Oracle User
    Update the Oracle Catalog
        Post-Installation Steps

Overview

This Reference page contains the steps and prerequisites you need to install Oracle Patch Set Updates (PSUs).
Prerequisites

Ensure that the following prerequisites are met before you begin installing the Oracle PSU:

    A functioning CareAware MultiMedia Archive running Oracle Database Engine Version 11.2.0.4 is required.

    Oracle PSU Patch 31537677 for Linux x86-64. See Cerner Distributions to download the current patch.

    Notes
        The October 2020 PSU Patch ( 31537677) is the latest available patch.
        The October 2019 PSU requires a new version of OPatch to be installed (6880880). See the Install New Version of OPatch (6880880) section for more information.

Preupgrade Steps
Back Up the Configuration File

As the root user, back up the configuration file system with ample space using the following command on High Availability (HA) systems, on one of the two nodes, where xxxxx is the path:

 root> mkdir /xxxxx/tarfiles
root> tar cvzf /xxxxx/tarfiles/usrimg.tgz /usr/imagedev/
root> tar cvzf /xxxxx/tarfiles/apache.tgz /usr/imagedev/httpd/conf/
root> tar cvzf /xxxxx/tarfiles/usrorcl.tgz /usr/oracle/admin/idb/pfile/
root> tar cvzf /xxxxx/tarfiles/cron.tgz /var/spool/cron/
root> tar cvzf /xxxxx/tarfiles/etcinitdimgdv.tgz /etc/init.d/imagedev

Install New Version of OPatch (6880880)

Extract the Oracle OPatch using the following commands: 

root> unzip p6880880_112200_Linux-x86-64.zip
root> chown -R oracle:oinstall OPatch
root> chmod -R 755 OPatch
root> su - oracle
oracle> export ORACLE_HOME=/usr/oracle/product/11.2.0
oracle> cd $ORACLE_HOME
oracle> mv OPatch OPatch.replaced
oracle> mv /<staging location of extracted OPatch>/OPatch $ORACLE_HOME
oracle> cd $ORACLE_HOME

Extract the Oracle Cumulative PSU

Extract the Oracle Cumulative PSU using the following command, where xxxxx is the Oracle Cumulative PSU:

root> unzip xxxxx
root> chown -R oracle:oinstall xxxxx
root> chmod -R 755 xxxxx

Perform PSU Prechecks

Verify space on any node that is capable of running the database by running the following command:
oracle> $ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseDir /xxxxx -oh $ORACLE_HOME
Prepare the System for Upgrade

HA clusters require you to run the following commands on all Symantec Veritas Cluster Server (VCS) HA nodes, where ddddd is the DB node, xxxxx is the gate node, yyyyy is node 1, and zzzzz is node 2:

root> hagrp -offline sgGate -sys xxxxx
root> hagrp -offline sgWeb -sys yyyyy
root> hagrp -offline sgWeb -sys zzzzz
root> hagrp -offline sgDbs -sys ddddd
root> hastop

Install the Oracle Critical Patch

Note

The Oracle Critical Patch must be installed on all nodes running Oracle in the CareAware MultiMedia HA Cluster.
The Oracle Database must be shut down on the node you are applying the patch. For HA environments, you may fail over the database to the secondary node.


Complete the following steps to install the Oracle critical patch:

    Update the staging location variable to the location from which you extracted the PSU. Enter the following command to change your working directory to the staging location, where xxxxx is the Oracle staging location:

    root> su - oracle
    oracle> cd xxxxx
    oracle> export ORACLE_HOME=/usr/oracle/product/11.2.0
    oracle> /usr/oracle/product/11.2.0/OPatch/opatch apply ./xxxxx/

    The below output is displayed. Your output may vary based on the version of the PSU that you have installed.

    Oracle Interim Patch Installer version 11.2.0.3.6
    Copyright (c) 2013, Oracle Corporation.  All rights reserved.

    Oracle Home      
    : /usr/oracle/product/11.2.0

    Central Inventory : /usr/oracle/oraInventory
     
    from           :
    /usr/oracle/product/11.2.0/oraInst.loc

    OPatch version   
    : 11.2.0.3.21

    OUI version      
    : 11.2.0.4.0
    Log file location :
    /usr/oracle/product/11.2.0/cfgtoollogs/opatch/opatch2019-04-26_11-22-15AM_1.log

    Verifying environment and performing prerequisite
    checks...

    OPatch continues with these patches:   31537677
    Do you want to proceed? [y|n]

    Enter Y in response to the following message: Do you want to proceed? [y|n]. Ensure that the following message is displayed: All checks passed.

    Enter your email address if you want to be informed of security issues and to install and start Oracle Configuration Manager. Alternatively, do not enter an email address, and enter Y when the following message is displayed: Do you wish to remain uninformed of security issues?

    Note

    Use your My Oracle Support email address for ease of access. See the following external resource for more information: Oracle Technical Support Policies.

    Shut down any Oracle instances running out of this ORACLE_HOME on the local system.
    Enter Y when the system displays the following message: Is the local system ready for patching? 

    Ensure that the following output is displayed:

    User Responded with: Y

    Backing up files...

    Applying sub-patch '29497421' to OH '/usr/oracle/product/11.2.0'

    Patching component oracle.rdbms, 11.2.0.4.0...

    Patching component oracle.rdbms.rman, 11.2.0.4.0...

    Patching component oracle.oracore.rsf, 11.2.0.4.0...

    Patching component oracle.rdbms.dbscripts, 11.2.0.4.0...

    Patching component oracle.rdbms.rsf, 11.2.0.4.0...

Verify Patch Installation

    Verify that the system displays the following output:

    Composite patch 31537677 successfully applied.
    Log file location: /usr/oracle/product/11.2.0/cfgtoollogs/opatch/opatch2020-<date>.log

    OPatch succeeded.

    Verify that the following message is displayed: OPatch succeeded.

Note

Investigate the contents of the listed log file in the output of your patch install for any errors.
Restart the Oracle Database

Enter the following command to restart the Oracle Database and Listener:

oracle> exit
 
root> /etc/init.d/dbora start

root> /etc/init.d/sqlnet start

Log in as an Oracle User

Note

This section only needs to be completed on the Oracle node on which the database has been restarted.


Enter the following command to log in as the Oracle user:

root> su - oracle

oracle>: sqlplus '/ as sysdba'

Update the Oracle Catalog

Complete the following steps to update the Oracle Catalog:

    Update the Oracle Catalog after the PSU has been installed by running the following command:

    SQL>@?/rdbms/admin/catbundle.sql psu apply 

    SQL> exit

    oracle> exit

    Ensure that the Patch is registered by the Oracle Database Engine, and examine the below file for the patch description. Ensure that the patch description matches the PSU number installed on both CareAware MultiMedia HA nodes.

    oracle> export ORACLE_HOME=/usr/oracle/product/11.2.0
    oracle> cd /usr/oracle/product/11.2.0/OPatch
    oracle> ./opatch lsinventory >> /usr/oracle/lsinventory_detail_11204_CAMM_idb_linux.txt
    root> vi /usr/oracle/lsinventory_detail_11204_CAMM_idb_linux.txt

    Reboot all nodes in the CareAware MultiMedia HA Cluster with the following command:

root> shutdown -r now

Note

While not absolutely necessary, running the command in Step 3 ensures that the system starts normally with the Oracle patches in place.


Post-Installation Steps

Verify that all upgraded nodes start without issue and that the service groups are distributed correctly if they are HA.

This page includes links to external resources. These resources are provided for reference purposes and should be used with caution. Contact your Cerner support team for more information about third-party content.
