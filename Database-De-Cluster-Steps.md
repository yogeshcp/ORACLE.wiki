Note

This Wiki is to help with the removal of a DB from RAC, i.e. going from 2 -> 1 for either 11.1 or 11.2 clusters, and also work for A/A/A nodes.
*For 3+ Clusters:* The commands ran on the node being kept must be run on *ALL* of the nodes being kept. Use a comma-separated list of those remaining nodes.
This process can be done in UPTIME, the Database you're KEEPING should be able to stay up the whole time.
Should take about 60-90 mins to complete.
Stop OEM Agent/Decommission

    Stop OEM agent, as Oracle user on the node being REMOVED:
    su - oracle
    stopAgent
    statusAgent
    Log into OEM 13c to Decommission the agent for the node being REMOVED
        Search for node being REMOVED
        Select the Agent "Target Type" entry -> Top left Agent drop down -> Target Setup -> Agent Decommission...
        Contiunue through all the prompts

    Create suppression and stop patrol, as root user on the node being REMOVED:
    su - patrol
    kpat
    fpat
    exit

Disable 2nd Instance and Move Admin

    Shutdown/Disable the 2nd Instance, as Oracle user on the node being REMOVED:

    For Databases With Services ONLY

    IF the database is using services (a/a/a), then verify any services dependent on the instance you are dropping.
    Look at the /atg/rac/*dbs_map_*.dat see if any service are ONLY on the instance you are dropping.
    For those services that need to be modified, run a command similar to this:
    srvctl modify service -d <db_name> -s <service_name> -n -i <new_instance>
    su - oracle
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
     
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    $GRID_HOME/bin/srvctl stop instance -i <db_inst> -d <db_name> -f
    $GRID_HOME/bin/srvctl disable instance -i <db_inst> -d <db_name>
     
    # Verify instance is stopped
    ps -ef | grep pmon
    Disable the 2nd Logfile Thread, as Oracle user on the node you're KEEPING

        Get the Group # to drop from the 2nd Thread:
        su - oracle
        sqlplus '/as sysdba'
        select status,group#,thread# from v$log;
         
        # Example Output:
        STATUS               GROUP#    THREAD#
        ---------------- ---------- ----------
        INACTIVE                  1          1
        ACTIVE                    2          1
        CURRENT                   3          1
        INACTIVE                  4          1
        CURRENT                   5          2
        INACTIVE                  6          2
        INACTIVE                  7          2
        ACTIVE                    8          2
         
        # So from above you need to drop Groups 5-8

        Disable/Drop the Groups related to Thread 2:
        sqlplus '/as sysdba'
        alter database disable thread 2;
         
        # The following commands are related to the above Example
        # You're Groups may be differend, DO NOT just run these alters
        ALTER DATABASE drop LOGFILE GROUP 5;
        ALTER DATABASE drop LOGFILE GROUP 6;
        ALTER DATABASE drop LOGFILE GROUP 7;
        ALTER DATABASE drop LOGFILE GROUP 8;
         
        # To drop any Logfile Group, it has to be in an 'INACTIVE' state. If the group you are trying to drop is not 'INACTIVE', you can switch the logfile few times
          
        ALTER SYSTEM SWITCH LOGFILE; # Run this command few times
        ALTER SYSTEM CHECKPOINT;
        select status,group#,thread# from v$log;

        Verify Thread 2 is dropped:
        sqlplus '/as sysdba'
        export
        select status,group#,thread# from v$log;
         
        # Example Output:
        STATUS               GROUP#    THREAD#
        ---------------- ---------- ----------
        INACTIVE                  1          1
        ACTIVE                    2          1
        CURRENT                   3          1
        INACTIVE                  4          1

    Backup the pfile for Admin, as Oracle user on the node being REMOVED:
    su - oracle
    # 11.1
    export ORACLE_HOME=/u01/oracle/product/11.1.0.7/db
     
    # 11.2
    export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
     
    export ORACLE_SID=admin1
    sqlplus '/as sysdba'
    create pfile='$ORACLE_HOME/dbs/adminpfile.ora' from spfile;
    exit

    Move Admin files from the node being REMOVED to the node being KEPT, as Oracle user on the node being REMOVED:
    su - oracle
    # 11.1
    export ORACLE_HOME=/u01/oracle/product/11.1.0.7/db
     
    # 11.2
    export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
     
    ls -l $ORACLE_HOME/dbs/*admin*
     
    # SCP all the admin files over to the node you're KEEPING
    /usr/bin/scp -rp $ORACLE_HOME/dbs/*admin* <HOST_KEEPING>:/$ORACLE_HOME/dbs/
    Stop Admin on the node being REMOVED and start it on the node being KEPT

        Stop/Remove Admin, as Oracle user on the node being REMOVED:
        su - oracle
        # 11.1
        export GRID_HOME=/u01/crs/oracle/product/crs
         
        # 11.2
        export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
         
        $GRID_HOME/bin/srvctl stop database -d admin
        $GRID_HOME/bin/srvctl remove database -d admin -f

        Start Admin, as Oracle user on the node being KEPT:
        su - oracle
        # 11.1
        Never ran the commands for this version, will update when we know the syntax
         
        # 11.2
        export ORACLE_SID=admin1
        export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
        export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
         
        $GRID_HOME/bin/srvctl add database -d admin -o $ORACLE_HOME -p +<DB>_DG1/admin/spfileadmin.ora -n admin -r primary -s open -y automatic -m world -a "<DB>_DG1,<DB>_DG_ARC"
        $GRID_HOME/bin/srvctl add instance -d admin -i admin1 -n <node>
        $GRID_HOME/bin/srvctl modify instance -d admin -i admin1 -s +ASM1
        $GRID_HOME/bin/srvctl start database -d admin
         
        # Since we moved over the pfile from dbs it should just start
        # Verify CRS Status
        $GRID_HOME/bin/crsctl status resource -t

    Remove 2nd Instance from CRS, as Oracle user on the node being KEPT:
    su - oracle
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
     
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    $GRID_HOME/bin/srvctl remove instance –i <db_inst> -d <db_name>

Remove Node From RAC Cluster

Note

The following commands are pulled from the 11.2 Oracle Documentation here.
If you run into any issues, please look over the "Deleting a Cluster Node on Linux and UNIX Systems" section in the above documentation.

For 11.1 Oracle Clusters you can refer to this page.

Location of inventory.xml file which the above workplan talks about modifying is: /u01/oracle/product/oraInventory/ContentsXML/inventory.xml.
Workplan also talks about verifying nodes under "CLUSTER_NODES" in inventory.xml file, but actually it is under "<NODE_LIST>".

    Check Pin Status, as Oracle user on the node being REMOVED:
    su - oracle
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
     
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    # 19c
    export GRID_HOME=/u01/grid/oracle/product/19/grid
     
    olsnodes -s -t

        If the node you want to removed IS pinned, un-pin it, as Oracle user on the node being REMOVED:
        sudo crsctl unpin css -n <node_deleting>
         
        # Check Status Again
        olsnodes -s -t

    Deconfig Clusterware, as root user on the node being REMOVED:
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
     
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    $GRID_HOME/crs/install/rootcrs.pl -deconfig -force
     
    # 19c
    export GRID_HOME=/u01/grid/oracle/product/19/grid
     
    $GRID_HOME/crs/install/rootcrs.sh -deconfig -force
     
    # When done, you should see: "Successfully deconfigured Oracle clusterware stack on this node"

    Delete the node from the Cluster, as root user on the node being KEPT:
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
     
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    $GRID_HOME/bin/crsctl delete node -n <node_deleting>

    Update nodelist, as Oracle user on the node being REMOVED:
    su - oracle
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
     
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    $GRID_HOME/oui/bin/runInstaller -updateNodeList ORACLE_HOME=$GRID_HOME "CLUSTER_NODES=<node_deleting>" CRS=TRUE -silent -local

    Remove the local Clusterware Home, as Oracle user on the node being REMOVED:
    su - oracle
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
     
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    $GRID_HOME/deinstall/deinstall -local
     
    # Just "enter" through all the prompts, when you get to "Do you want to continue (y - yes, n - no)? [n]:" enter "y"
    # It will then generate another command you will need to run as root user in another session for the node being REMOVED
    # Run that command in the new session, let it finish, you will see "Successfully deconfigured Oracle clusterware stack on this node"
    # Then return to the other session and hit "enter" until it finishes

    Update nodelist for GRID and RDBMS, as Oracle user on the node being KEPT:
    su - oracle
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
    export ORACLE_HOME=/u01/oracle/product/11.1.0.7/db
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
    export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
     
    $GRID_HOME/oui/bin/runInstaller -updateNodeList ORACLE_HOME=$GRID_HOME "CLUSTER_NODES=<node_being_kept>" CRS=TRUE -silent -local
    $ORACLE_HOME/oui/bin/runInstaller -updateNodeList "CLUSTER_NODES=<node_being_kept>" ORACLE_HOME=$ORACLE_HOME -silent -local

    Verify the nodelist, as Oracle user on the node being KEPT:
    su - oracle
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
     
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    cluvfy stage -post nodedel -n <node_deleting>
     
    # Example Output:
    Performing post-checks for node removal
     
    Checking CRS integrity...
     
    Clusterware version consistency passed
     
    CRS integrity check passed
     
    Node removal check passed
     
    Post-check for node removal was successful.

    Check CRS Status, as Oracle user on the node being KEPT:
    su - oracle
    # 11.1
    export GRID_HOME=/u01/crs/oracle/product/crs
     
    # 11.2
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    $GRID_HOME/bin/crsctl status resource -t
     
    # Verify all services that are running should be

Post Steps

    Update tnsnames all the nodes: MAKE SURE TO REMOVE the <node_deleting> FROM ALL THE FILES!
        Update Admin to point to the node being KEPT
        Can remove all entries related to the <node_deleting> Instance
    Update DBSTATS cronjobs to point to <node_being_kept> Instance
    Make sure to complete PI 1733 on the <node_being_kept>
    Log a ticket to Kart to remove the <node_deleting> from audits
    Following are FOR Databases With Services ONLY:

        Remove the drop instance from the mapper file for a/a/a sites, should be ran on the PRIMARY node of the cluster: 
        # Will be similar to these steps
        cd /atg/rac
        cp -p <mapping file> <mappingfile>_pre-decluster
         
        mv <DB_name_directory> <DB_name_directory>_pre-decluster
         
        vi mapping file to reflect dropped instance.
         
        # Run the create script again so that files reflect the new configuration:
        /atg/rac/dm2_dbs_gen_db.ksh <mapping file>

Setup Backups

    Setup RMAN Toolkit on node being KEPT

    Install RMAN Toolkit, as Oracle user on the node being KEPT:
    su - oracle
    sudo chmod 777 /atg
    mkdir /atg/install
    chmod 755 /atg/install
    mkdir /atg/rman
    chown -R oracle:oinstall /atg/rman
    chown -R oracle:oinstall /atg/install
    cd /atg/rman/
    wget -N -P /atg/rman http://taspmoftpt01/files/oracle/cwx_rman/phase3/backup_mgr.sh
    sudo /usr/bin/dos2unix /atg/rman/backup_mgr.sh
    sudo chown oracle:oinstall /atg/rman/backup_mgr.sh
    sudo chmod 755 /atg/rman/backup_mgr.sh
    cd /atg/rman
    sudo /atg/rman/backup_mgr.sh
     
    ->  9) Configure New Footprint [root]
    # Type in "oracle"
    # Run the following:
    -> 2) Configure Variable and oracle's or other instance owner's .profile
    -> 3) Extract and Install Scripts
     
    -> 5) Exit
     
    mkdir -p /atg/common/
    chown -R oracle:oinstall /atg/common
    chmod -R 755 /atg/common
    wget -N -P /atg/common http://taspmoftpt01/files/atg/install/Cerner_ATG_Common_Version3_1_Inst.tar
    tar -xvof /atg/common/Cerner_ATG_Common_Version3_1_Inst.tar -C /atg/common
    cd /atg/common/Cerner_ATG_Common_Version3_1
    /atg/common/Cerner_ATG_Common_Version3_1/script_install.ksh
    cd ~
    rm -rf /atg/rman/version5_2/common
    ln -s /atg/common/version3_1 /atg/rman/version5_2/common
    rm -rf /atg/common/Cerner_ATG_Common_Version3_1
    rm -rf /atg/common/Cerner_ATG_Common_Version3_1_Inst.tar
    sudo chmod 755 /atg
     
    # NOTE: You will need to EXIT Oracle, and su - oracle to pick up the .profile changes

    Create new directories for the backup files, as Oracle user on the node being KEPT:
    su - oracle
    cd $RMAN_HOME
    mkdir -pm 755 <PROD>
    mkdir -pm 755 ADMIN

    Move all the backup file from the node being REMOVED to the node being KEPT, as Oracle user on the node being REMOVED:
    su - oracle
    /usr/bin/scp -rp $RMAN_HOME/ADMIN/* <HOST_KEEPING>:$RMAN_HOME/ADMIN/
    /usr/bin/scp -rp $RMAN_HOME/<PROD>/* <HOST_KEEPING>:$RMAN_HOME/<PROD>/

    Modify the RMAN_ENV_<PROD> file, as Oracle user on the node being KEPT:
    su - oracle
    vi $RMAN_HOME/<PROD>/RMAN_ENV_<PROD>
     
    # Change the ORACLE_SID=<prod>2
    # Should be the 1st instance now
    # Save and quit:
    wq!

    Re-Register the DB's (<PROD> and Admin) in backup_mgr.sh, as Oracle user on the node being KEPT:
    su - oracle
    /atg/rman/backup_mgr.sh
     
    -> 8) Maintenance Options [non root id]
     
    # Run the following for BOTH <PROD> and Admin:
    -> 5) Configure tnsnames.ora
    -> 6) Register a Database with the Catalog
    -> 7) Verify NBU Symbolic Link
    Log a ticket to the NBU Team to move the backups from <node_deleting> to <node_being_kept>
        Go to Ask
        Search for "Backup Request"
        Log a ticket to Backup Request saying to move backups from <node_removed> to <node_being_kept>

        When the NBU Team says they updated their end, do a test backup of the controlfiles, as Oracle user on the node being KEPT:
        su - oracle
         
        $RMAN_HOME/rman_backup <prod> tape 1 controlfile
        $RMAN_HOME/rman_backup admin tape 1 controlfile
         
        # They should be successful, if not, fix the issue

    Add the archive log backup cronjobs, as Oracle user on the node being KEPT:
    su - oracle
    crontab -e
     
    ## Archivelog Backup
    00,15,30,45 * * * * /atg/rman/version5_2/<PROD>/archivelog_backup_<PROD>.ksh
    00,15,30,45 * * * * /atg/rman/version5_2/ADMIN/archivelog_backup_ADMIN.ksh
     
    # Save and quit:
    wq!