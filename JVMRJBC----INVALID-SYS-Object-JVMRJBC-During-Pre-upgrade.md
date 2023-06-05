JVMRJBC  - This package defines the API to java$jvm$rjbc and related routines or simply termed as JVM utility for working with LOBs (initdbj).

Summary:-

Prechecks for up-gradation to 19c we found out that the JVMRJBC package body has been invalid under SYS. Hence we tried to recompile it as there were errors while compiling the package body. We then tried to check if the JServer JAVA Virtual Machine is installed. As the component was not present we had to remove/drop the package body. Therefore the issue was resolved.

Errors:-

SYS@P0440
2022-06-08 22:41:14 - SQL> set lines 132 pages 100
Select object_name,owner,object_type from dba_objects where owner='SYS' and status!='VALID';
2022-06-08 22:42:00 - SQL>

OBJECT_NAME                    OWNER                          OBJECT_TYPE
------------------------------ ------------------------------ -------------------
DBA_FGA_AUDIT_TRAIL            SYS                            VIEW
DBA_COMMON_AUDIT_TRAIL         SYS                            VIEW
JVMRJBC                        SYS                            PACKAGE BODY
FGA_LOG$FOR_EXPORT             SYS                            VIEW

SYS@P0440
2022-06-08 22:42:28 - SQL> ALTER VIEW DBA_FGA_AUDIT_TRAIL COMPILE;

View altered.

SYS@P0440
2022-06-08 22:43:06 - SQL> ALTER VIEW DBA_COMMON_AUDIT_TRAIL COMPILE;

View altered.

SYS@P0440
2022-06-08 22:43:42 - SQL> ALTER VIEW FGA_LOG$FOR_EXPORT COMPILE;

View altered.

SYS@P0440
2022-06-08 22:44:01 - SQL> ALTER PACKAGE JVMRJBC COMPILE BODY;

Warning: Package Body altered with compilation errors.

SYS@P0440
2022-06-08 22:44:36 - SQL> show errors
Errors for PACKAGE BODY JVMRJBC:

LINE/COL ERROR
-------- -----------------------------------------------------------------
8/7      PL/SQL: SQL Statement ignored
8/19     PL/SQL: ORA-00942: table or view does not exist
19/5     PL/SQL: SQL Statement ignored
19/12    PL/SQL: ORA-00942: table or view does not exist
26/7     PL/SQL: SQL Statement ignored
26/32    PL/SQL: ORA-00942: table or view does not exist
33/7     PL/SQL: SQL Statement ignored
33/31    PL/SQL: ORA-00942: table or view does not exist
40/5     PL/SQL: SQL Statement ignored
40/29    PL/SQL: ORA-00942: table or view does not exist
48/5     PL/SQL: SQL Statement ignored
48/17    PL/SQL: ORA-00942: table or view does not exist


Solution:-

Step 1: Check if the Oracle JVM existence in the database:

SYS@P0440
2022-06-08 23:05:17 - SQL> select comp_name, version, status from dba_registry;

COMP_NAME
------------------------------------------------------------------------------------------------------------------------------------
VERSION                        STATUS
------------------------------ -----------
Oracle XML Database
11.2.0.4.0                     VALID

Oracle Workspace Manager
11.2.0.4.0                     VALID

Oracle Database Catalog Views
11.2.0.4.0                     VALID

Oracle Database Packages and Types
11.2.0.4.0                     VALID

Oracle Real Application Clusters
11.2.0.4.0                     VALID

SYS@P0440
2022-06-08 23:13:52 - SQL> SELECT version, status FROM dba_registry WHERE comp_id = 'JAVAVM';

no rows selected

Step 2: If the above query returns "no rows selected" then there is no Oracle JVM in the database so check for invalid objects as shown below:

NOTE:- PLEASE PROCEED ONLY IF THE JVM COMPONENT IS NOT INSTALLED

SYS@P0440
2022-06-08 23:15:02 - SQL> SELECT owner, object_name, object_type FROM dba_objects WHERE status = 'INVALID' and owner='SYS';

OWNER                          OBJECT_NAME                    OBJECT_TYPE
------------------------------ ------------------------------ -------------------
SYS                            JVMRJBC                        PACKAGE BODY

Step 3:- If the objects mentioned below exist, you can safely drop them:
---------------------------------------------------------------------------
DROP PACKAGE dbms_java;
DROP PACKAGE dbms_java_definers;
DROP PACKAGE jvmrjbc;
DROP PACKAGE dbms_java_misc;
DROP PUBLIC SYNONYM dbms_java;
DROP FUNCTION dbj_short_name;
DROP PUBLIC SYNONYM dbj_short_name;
----------------------------------------------------------------------------
SYS@P0440
2022-06-08 23:15:35 - SQL> DROP PACKAGE jvmrjbc;

Package dropped.

SYS@P0440
2022-06-08 23:16:33 - SQL> SELECT owner, object_name, object_type FROM dba_objects WHERE status = 'INVALID' and owner='SYS';

OWNER                          OBJECT_NAME                    OBJECT_TYPE
------------------------------ ------------------------------ -------------------
SYS                            DBMS_JAVA                      PACKAGE BODY

SYS@P0440
2022-06-08 23:16:39 - SQL> DROP PACKAGE dbms_java;

Package dropped.

SYS@P0440
2022-06-08 23:16:51 - SQL> SELECT owner, object_name, object_type FROM dba_objects WHERE status = 'INVALID' and owner='SYS';

OWNER                          OBJECT_NAME                    OBJECT_TYPE
------------------------------ ------------------------------ -------------------
SYS                            DBJ_SHORT_NAME                 FUNCTION

SYS@P0440
2022-06-08 23:16:56 - SQL> DROP PUBLIC SYNONYM dbj_short_name;

Synonym dropped.

SYS@P0440
2022-06-08 23:17:08 - SQL> SELECT owner, object_name, object_type FROM dba_objects WHERE status = 'INVALID' and owner='SYS';

OWNER                          OBJECT_NAME                    OBJECT_TYPE
------------------------------ ------------------------------ -------------------
SYS                            DBJ_SHORT_NAME                 FUNCTION

SYS@P0440
2022-06-08 23:17:13 - SQL> DROP FUNCTION dbj_short_name;

Function dropped.

SYS@P0440
2022-06-08 23:17:27 - SQL> Select object_name,owner,object_type from dba_objects where owner='SYS' and status!='VALID';

no rows selected

Additional Notes:
How to Check or Verify if the Oracle JVM is Installed in the Database (Doc ID 397770.1)

Invalid JVM Objects in Oracle Database After Applying Mitigation / OJVM Patches (Doc ID 1964721.1)

