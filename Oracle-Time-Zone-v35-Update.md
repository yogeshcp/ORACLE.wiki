Introduction

This wiki page contains the procedure for upgrading to Oracle RDBMS DST / "Time Zone" version 35.  The procedure applies to Oracle database server 11.2.0.4, 12.2.0.1, and 19 for the AIX and Linux platforms. 

The Time Zone Database (often called tz, tzdata, zoneinfo, IANA time zone database, or Olson database ) contains code and data that represent the history of local time for many representative locations around the globe. It is updated periodically to reflect changes made by political bodies to time zone boundaries, UTC offsets, and daylight-saving rules.

The time zone database is included in Oracle RDBMS DST versions/patches.

Oracle has stated in Doc ID 412160.1 "For RDBMS DSTv8 and below the timezone transition tables cover a time frame up to the year 2020, so for a date beyond 2020 you will get not the expected result. RDBMS DST updates from RDBMS DSTv9 onwards expand this to the year 2040.".  Due to this limitation, it highly recommends upgrading the database time zone data to version 35 for any database using DSTv8 or earlier.

Many Oracle databases using release 11.2.0.4 or later have a RDBMS DST version of 14 or later.  The RDBMS DST version does not need to be updated in these cases.  IANA tzdata2010j is used by RDBMS DSTv14.  Olson versions 2016f (DSTv27), 2018i (DSTv34), and 2019b (DSTv34) are used as of October 2020.  Since these versions of the time zone database are newer than version 2010j/DSTv14, It recommends updating the RDBMS DST version so it is greater than or equal to the Olson version. 

This update requires a full downtime of any applications that may use the Oracle database.  

More information is available from the following references.  
Check the RDBMS DST Version

Check the version for each non-CDB, CDB, except -MGMTDB, and PDB, except for PDB$SEED.  Do not attempt to change the DST version of any container/pdb for -MGMTDB (i.e. PDB$SEED, GIMR_DSCREP_10).   Do not attempt to change the DST version of PDB$SEED in CDBs that are not -MGMTDB.  CDBs and PDBs are used with Oracle release 12.2.0.1 and later.

If version 35 or later is in use, no further action is required. 

If version 14 or later is in use, the decision to update to DST version 35 will depend on the Olson time zone version used by the related domain.

All steps are executed as the Oracle software owner (i.e. oracle).

    Run below queries to determine the DST version.  The example query results indicate no action is needed.


    $ export ORACLE_HOME=<database server home>
    $ export ORACLE_SID=<oracle_sid>
    $ $ORACLE_HOME/bin/sqlplus / as sysdba

    col property_value format a30
    select property_name, property_value
    from DATABASE_PROPERTIES
    where property_name in ('DST_PRIMARY_TT_VERSION', 'DST_SECONDARY_TT_VERSION', 'DST_UPGRADE_STATE');

    PROPERTY_NAME                  PROPERTY_VALUE
    ------------------------------ ------------------------------
    DST_UPGRADE_STATE              NONE
    DST_PRIMARY_TT_VERSION         35
    DST_SECONDARY_TT_VERSION       0

    select filename,version from v$timezone_file;

      FILENAME                VERSION
    -------------------- ----------
    timezlrg_35.dat                35

    -- If PDBs exist, connect to each PDB except PDB$SEED or GIMR_DSCREP_10 and repeat the queries.
    show con_name
    show pdbs
    alter session set container=<pdb name>;


Check the Olson Version

Connect to an application node for each domain.  Setup the domain environment variables.  Execute "timezone -config".  Compare the time zone versions between Millennium and the database, when the domain is using an Olson version after 2010j. 

root@testapp1:/root> envset test
Environment 'test' set.
root:test@testapp1:/root>  timezone -config
environment configuration
-------------------------
   system time zone:      America/Chicago
   clock synchronization: enabled
   default mode:          UTC
   olson version:         2007i

logical values
--------------
   DATE_MODE = UTC
   DATE_TIMEZONE = <undefined>
   DATE_NOSYNC = <undefined>


RDBMS DSTv35 update rules.
less than 9	NA	Yes
less than 27	2016f	Yes
less than 34	2018i or 2019b	Yes
greater than 8 (i.e 14,18,26,31,32)	2007i	Optional
RDBMS DSTv8 Defect

Queries of timestamps within the Daylight Savings Time period for years before and after 2020 will display the affect of the defect in DSTv8 and earlier.

Example:

SQL> select timestamp '2019-08-01 01:00:00 US/EASTERN' from dual union all
select timestamp '2020-08-01 01:00:00 US/EASTERN' from dual union all
select timestamp '2021-08-01 01:00:00 US/EASTERN' from dual union all
select timestamp '2022-08-01 01:00:00 US/EASTERN' from dual;  

TIMESTAMP'2019-08-0101:00:00US/EASTERN'
---------------------------------------------------------------------------
01-AUG-19 01.00.00.000000000 AM US/EASTERN
01-AUG-20 01.00.00.000000000 AM US/EASTERN
01-AUG-21 02.00.00.000000000 AM US/EASTERN
01-AUG-22 02.00.00.000000000 AM US/EASTERN

SQL> select '2019', TO_CHAR(FROM_TZ(TIMESTAMP '2019-08-01 01:00:00', 'America/New_York'),'TZD') from dual union all
select '2020', TO_CHAR(FROM_TZ(TIMESTAMP '2020-08-01 01:00:00', 'America/New_York'),'TZD') from dual union all
select '2021', TO_CHAR(FROM_TZ(TIMESTAMP '2021-08-01 01:00:00', 'America/New_York'),'TZD') from dual union all
select '2022', TO_CHAR(FROM_TZ(TIMESTAMP '2022-08-01 01:00:00', 'America/New_York'),'TZD') from dual; 

'201 TO_
---- ---
2019 EDT
2020 EDT
2021 EST
2022 EST

In these examples, the hour in the results for 2021 and 2022 is 1 hour later than expected.  Standard time is returned, instead of Daylight time.
Guaranteed Restore Point

Archive mode and database recovery file destination parameters are required to create a guaranteed restore point, which can be used to quickly reverse the changes made by utltz_upg_apply.sql.  A guaranteed restore point is not required, but it is recommended.

For RAC databases, the location and disk quota must be the same for all instances. To accomplish this, Oracle recommends that you place the flash recovery area on shared ASM disks. In addition, you must set the DB_RECOVERY_FILE_DEST and DB_RECOVERY_FILE_DEST_SIZE parameters to the same values on all instances. To use the Flash Recovery feature, you must first configure the flash recovery area for each instance in your Oracle RAC cluster.

DB_RECOVERY_FILE_DEST_SIZE must be set before DB_RECOVERY_FILE_DEST.

Archive mode is required to set the DB_RECOVERY_FILE_DEST* parameters.

Changing the archive mode requires a database downtime.

The parameters may be set in uptime, if archive mode is already enabled.
Upgrading the Time Zone Data Using the utltz_* Scripts
Pre-Downtime

    Download DSTv35_<OS>.tar, if patch 31335037: RDBMS - DSTV35 UPDATE - TZDATA2020A is not installed in the RDBMS home.  The patch is included in clone images and quarterly patch sets as of October 2020 (RU 19.9).  

 If the patch is installed, skip to step 5.

        CWx associates should use the wiki page Oracle Time Zone Update.


              For Client-Hosted environments without an Oracle support contract , download Patch 31335037: RDBMS - DSTV35 UPDATE - TZDATA2020A from https://support.oracle.com and apply the patch.  To update the RDBMS DST version, follow the instructions in the appropriate documents from Oracle.
            Applying the DSTv35 update for the Oracle Database (Doc ID 2676922.1)
            Scripts to update the RDBMS DST (timezone) version in an 11gR2 or 12c database . (Doc ID 1585343.1)
            Oracle Database Database Globalization Support Guide 19c Section 4.7 Upgrading the Time Zone File and Timestamp with Time Zone Data


    Place DSTv35_<OS>.tar in the directory /home/oracle.  Extract the contents of the file to /home/oracle.

    tar -xvf DSTv35_<OS>.tar

    Set Oracle environment variables.


    export ORACLE_HOME=<oracle_home>
    export ORACLE_SID=<oracle_sid>

    Executendstv35_update.ksh.   This is equivalent to installing Patch 31335037: RDBMS - DSTV35 UPDATE - TZDATA2020A.  Errors/info will be printed to screen and log. Check for "No errors found." for success. 

    Execute dstv35_update.ksh in each standby environment, since it is equivalent to installing Patch 31335037.    Changes made by the utltz scripts will be applied to the standby through media recovery.


    /home/oracle/dstv35_update.ksh

    Purge the stats history by setting retention period to 0, purging, and setting retention back to original value from the first query.


    select systimestamp - dbms_stats.get_stats_history_availability from dual;

    SYSTIMESTAMP-DBMS_STATS.GET_STATS_HISTORY_AVAILABILITY
    ---------------------------------------------------------------------------
    +000000031 04:05:22.483314000

    -- disable stats retention
    exec dbms_stats.alter_stats_history_retention(0);

    -- remove all the stats
    exec DBMS_STATS.PURGE_STATS(systimestamp);

    -- check the result of the purge operation
    select count(*) from SYS.WRI$_OPTSTAT_HISTGRM_HISTORY;
    select count(*) from SYS.WRI$_OPTSTAT_HISTHEAD_HISTORY;

    --reset retention back to the value returned by the first query (i.e. 31 days)
    exec dbms_stats.alter_stats_history_retention(31);

    -- If PDBs exist, connect to each PDB except PDB$SEED or GIMR_DSCREP_10 and repeat the purge.
    show con_name
    show pdbs
    alter session set container=<pdb name>;

    Execute utltz_upg_check.sql

    Check /home/oracle/DSTv35/utltz_upg_check.spool for errors and correct any errors that are found.


    cd /home/oracle/DSTv35_<OS>

    $ORACLE_HOME/bin/sqlplus / as sysdba

    spool utltz_upg_check.spool
    @utltz_upg_check.sql
    spool off

    -- If PDBs exist, connect to each PDB except PDB$SEED or GIMR_DSCREP_10 and repeat the check.
    show con_name
    show pdbs
    alter session set container=<pdb name>;


    Downtime

    Stop all applications using the database using the standard shutdown procedures.


    Set Oracle variables.


    export ORACLE_HOME=<oracle_home>
    export ORACLE_SID=<oracle_sid>

    A GRP (Guaranteed Restore Point) may be created, if the database has been configured to allow this.

    Example:

    CREATE RESTORE POINT pre_tz GUARANTEE FLASHBACK DATABASE;

    Set cluster_database to false in the spfile for a RAC database.  Skip this step for non-RAC databases.


    show parameter cluster_database;


        If cluster_database = true then it needs to be set to false before shutting down DB.

        alter system set cluster_database=FALSE scope=spfile sid='*';

         Shutdown Database. 


        $ORACLE_HOME/bin/srvctl stop database -d <db_name>

        Start first instance only.


        $ORACLE_HOME/bin/srvctl start instance -i <db_name>1 -d <db_name>



    Execute the script utltz_upg_apply.sql.  The script will perform the automated steps:
    (Script runs the following automatically not SE/DBA)
     shutdown instance
     startup in upgrade mode
     run apply for sys tables
     shutdown and restart normal
     update other user tables

    Check the output and spool file for any errors.  See the Known Issues section for examples.

    If the database is a CDB, except for -MGMTDB, repeat this step for cdb$root and each PDB, except for PDB$SEED.

    cd /home/oracle/DSTv35_<OS>

    $ORACLE_HOME/bin/sqlplus / as sysdba

    spool utltz_upg_apply.spool
    @utltz_upg_apply.sql
    spool off
    exit

    -- If PDBs exist, connect to each PDB except PDB$SEED or GIMR_DSCREP_10 and repeat the RDBMS DST upgrade.
    show con_name
    show pdbs
    alter session set container=<pdb name>;



    If cluster_database was set to false in step 10, set cluster_database back to true.


    alter system set cluster_database=TRUE scope=spfile sid='*';


        Stop the database


        $ORACLE_HOME/bin/srvctl stop database -d <db_name>

        Start the database


        $ORACLE_HOME/bin/srvctl start database -d <db_name>

    Validate the DST version is now version 35.

    col property_value format a30
    select property_name, property_value
    from DATABASE_PROPERTIES
    where property_name in ('DST_PRIMARY_TT_VERSION', 'DST_SECONDARY_TT_VERSION', 'DST_UPGRADE_STATE');

    PROPERTY_NAME                  PROPERTY_VALUE
    ------------------------------ ------------------------------
    DST_UPGRADE_STATE              NONE
    DST_PRIMARY_TT_VERSION         35
    DST_SECONDARY_TT_VERSION       0


    select filename,version from v$timezone_file;


      FILENAME                VERSION
    -------------------- ----------
    timezlrg_35.dat                35

    -- If PDBs exist, connect to each PDB except PDB$SEED or GIMR_DSCREP_10 and repeat the queries.
    show con_name
    show pdbs
    alter session set container=<pdb name>;

    Verify the RDBMS DST correction by querying  timestamps within the Daylight Savings Time period for years before and after 2020. 

    Example:

    select timestamp '2019-08-01 01:00:00 US/EASTERN' from dual union all
    select timestamp '2020-08-01 01:00:00 US/EASTERN' from dual union all
    select timestamp '2021-08-01 01:00:00 US/EASTERN' from dual union all
    select timestamp '2022-08-01 01:00:00 US/EASTERN' from dual;  4

    TIMESTAMP'2019-08-0101:00:00US/EASTERN'
    ---------------------------------------------------------------------------
    01-AUG-19 01.00.00.000000000 AM US/EASTERN
    01-AUG-20 01.00.00.000000000 AM US/EASTERN
    01-AUG-21 01.00.00.000000000 AM US/EASTERN
    01-AUG-22 01.00.00.000000000 AM US/EASTERN


    select '2019', TO_CHAR(FROM_TZ(TIMESTAMP '2019-08-01 01:00:00', 'America/New_York'),'TZD') from dual union all
    select '2020', TO_CHAR(FROM_TZ(TIMESTAMP '2020-08-01 01:00:00', 'America/New_York'),'TZD') from dual union all
    select '2021', TO_CHAR(FROM_TZ(TIMESTAMP '2021-08-01 01:00:00', 'America/New_York'),'TZD') from dual union all
    select '2022', TO_CHAR(FROM_TZ(TIMESTAMP '2022-08-01 01:00:00', 'America/New_York'),'TZD') from dual; 

    '201 TO_
    ---- ---
    2019 EDT
    2020 EDT
    2021 EDT
    2022 EDT

    In these examples, the hour in the results is the same for 2019 through 2022.  Daylight time is returned for 2019 through 2022. 


    Remove the GRP, if one was created.


    drop restore point pre_tz;


    Startup

    Start all applications that use the database.  Using the standard startup procedures.

Known Issues

This error was encountered by utltz_upg_apply.sql.  The solution is to execute @?/rdbms/admin/dbmsutil.sql and then execute utltz_upg_apply.sql again.

ERROR at line 8:
ORA-06550: line 8, column 5:
PLS-00201: identifier 'RAISE_APPLICATION_ERROR' must be declared
ORA-06550: line 8, column 5:
PL/SQL: Statement ignored



