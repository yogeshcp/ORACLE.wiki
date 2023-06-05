These steps are to create a New Shell Database, just enough to open it.
Below are two ways of creating the DB Shell, a SQL script OR DBCA.

Shell Creation Using a SQL Script

    Create the needed ASM disk groups for the Target Database
        i.e. <DB_NAME>_DG1 and <DB_NAME>_DG_FLASH

    Create a pfile file with the CWx Standards, found here, as an Oracle user:
    su - oracle
    cd /home/oracle
     
    vi <db_name>pfile.ora
     
    # Place all parameters in the file
    # Save and quit:
    wq!
        Ensure the db_create_file_dest is set correctly
        cluster_database must be set to FALSE for initial database creation

    Make the SQL script to create the Target Database shell, as Oracle user:
    cd /home/oracle
     
    vi db_shell_creation.sql
     
    # Place the following in the script, with the update values
     
    CREATE DATABASE <db_name>
       USER SYS IDENTIFIED BY <sys_password>
       USER SYSTEM IDENTIFIED BY <system_password>
    LOGFILE
       GROUP 1 ('+<DB_NAME>_DG1','+<DB_NAME>_DG_FLASH') SIZE 2048M,
       GROUP 2 ('+<DB_NAME>_DG1','+<DB_NAME>_DG_FLASH') SIZE 2048M,
       GROUP 3 ('+<DB_NAME>_DG1','+<DB_NAME>_DG_FLASH') SIZE 2048M,
       GROUP 4 ('+<DB_NAME>_DG1','+<DB_NAME>_DG_FLASH') SIZE 2048M
       MAXLOGFILES 121
       MAXLOGMEMBERS 2
       MAXLOGHISTORY 1815
       MAXDATAFILES 4088
       MAXINSTANCES 16
       CHARACTER SET WE8MSWIN1252
       NATIONAL CHARACTER SET AL16UTF16
    EXTENT MANAGEMENT LOCAL
    DEFAULT TEMPORARY TABLESPACE temp
    UNDO TABLESPACE undotbs1
    DEFAULT TABLESPACE misc;
     
    # Save and quit:
    wq!

    Export ORACLE_HOME/SID, as Oracle user:
    # 11.2
    export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
     
    export ORACLE_SID=<sid>

    Startup the new Target Database in nomount, as Oracle user:
    sqlplus '/as sysdba'
     
    startup nomount exclusive pfile='/home/oracle/<db_name>pfile.ora';

        Run the SQL creation script:
        @/home/oracle/db_shell_creation.sql

        Create the schema:
        @?/rdbms/admin/catalog.sql
        @?/rdbms/admin/catproc.sql
        @?/sqlplus/admin/pupbld.sql

    Create a spfile, as Oracle user:
    export ORACLE_SID=<sid>
    sqlplus '/as sysdba'
     
    create spfile='+<DB_NAME>_DG1/<db_name>/spfile<db_name>.ora' from pfile='/home/oracle/<db_name>pfile.ora';
    exit
     
    # cd to dba and create the spfile
    cd $ORACLE_HOME/dbs
    vi init<sid>.ora
     
    # Place the following in the file
     
    SPFILE='+<DB_NAME>_DG1/<db_name>/spfile<db_name>.ora'
     
    # Save and quit:
    wq!

    Bounce the Target Database to verify it is using the spfile now, as Oracle user:
    export ORACLE_SID=<sid>
    sqlplus '/as sysdba'
     
    shutdown immediate
    startup
     
    show parameter pfile
     
    # If the Target Database didn't start, troubleshoot

    Add Target Database to GRID, as Oracle user:
    # 11.2
    export ORACLE_SID=<sid>
    export ORACLE_HOME=/u01/oracle/product/11.2.0.4/db
    export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid
     
    NOTE - use the "-i <sid>" parameter in Restart environments.
    $GRID_HOME/bin/srvctl add database -d <db_name> -i <sid> -o $ORACLE_HOME -p +<DB_NAME>_DG1/<db_name>/spfile<db_name>.ora -r primary -s open -y automatic -m world -a "<DB_NAME>_DG1,<DB_NAME>_DG_FLASH"
    $GRID_HOME/bin/srvctl add instance -d <db_name> -i <sid> -n <node>        ####Clusterware only
    $GRID_HOME/bin/srvctl modify instance -d <db_name> -i <sid> -s +ASM1    ####Clusterware only
    $GRID_HOME/bin/srvctl start database -d <db_name>
     
    # Verify CRS Status
    $GRID_HOME/bin/crsctl status resource -t
    Apply the newest PSU, if needed follow the workplan here.
    Have the Client CWx Team add the new Database in KART