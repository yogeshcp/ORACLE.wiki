    1Introduction
    2Implement the Third Workaround Option
        2.1Check Bug Condition
        2.2Check Possible Scope
        2.3Execute DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS, except for SYSTEM
        2.4Execute DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS for SYSTEM
        2.5Verification

Introduction

Oracle has been installing patch 28620376 in a rolling downtime since January 2019. It is installed in 11.2.0.4, 12.2.0.1, and 19c. The readme was recently changed to indicate the patch should not be installed in a rolling downtime.  Oracle development has confirmed the patch should not be installed during a rolling downtime. 

Oracle does not recommend quarterly patches that require a full database downtime.  Our clients may choose to install patch 28620376 during a full database downtime. 

The bug fix is included in release 21c and later.

The bug may be encountered even if patch 28620376 is installed, but <OH>/sqlpatch/28620376/postinstall.sql or datapatch was not executed. 

The symptoms of the bug are that negative values may be displayed for columns BLOCKS or BYTES of dba_segments when bytes or blocks is greater than 2147483647.  The bug conditions are intermittent across databases and segments within a database. 

There are three workarounds to bug 28620376.   Interactive sql statements may use options 1 and 2.  Options 1 and 2 are not feasible for existing software that queries dba_segments.  Option 3 is acceptable for existing software that queries dba_segments. 

1) Query sys_dba_segs:

set numwidth 20
select bytes, blocks from sys_dba_segs where owner = '&owner' and segment_name = '&segment_name';

 2) Query dba_segments converting the negative number to unsigned integer:

set numwidth 20
select case when blocks < 0 then blocks + power(2, 32) "BLOCKS" from dba_segments where owner = '&owner' and segment_name = '&segment_name';

 3) Execute DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS ('&TABLESPACE_NAME');

This changes a flag in the data dictionary to get the number of blocks from the data dictionary instead of the segment header.


DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS may be executed only after a significant issue is caused by bug 28620376.   It may be executed for just the one tablespace involved in the error.  It may be executed for all tablespaces that contain segments that exhibit the error condition of negative numbers.  It may be executed for all tablespaces as a proactive measure to prevent occurrences of the bug.  Oracle recommends the proactive execution of the procedure. 

References:

    Bug 28620376 - dba_segments view reports table negative segment size (Doc ID 28620376.8)
    DBA_SEGMENTS view reports table negative segment size (Doc ID 2500843.1)


Implement the Third Workaround Option

Oracle recommends execution of  DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS for all tablespaces as a proactive measure to prevent occurrences of the bug.  This method only needs to be implemented once, unlike the requirement to install each new version of patch 28620376

The workaround may not take effect immediately.  It may be necessary to wait a few minutes (i.e. 10 minutes) and verify the bug condition has been resolved.  If it has not, execute the pl/SQL procedure for the tablespaces that still contain segments with negative sizes.
Check Bug Condition

Connect to the desired non-CDB, CDB, or PDB.

select d.owner,d.segment_name,d.bytes,d.blocks 
from dba_segments d 
where (d.bytes < 0 
or d.blocks < 0)
order by 1,2;


Check Possible Scope

Connect to the desired non-CDB, CDB, or PDB.

select d.owner,d.segment_name,d.bytes,d.blocks 
from dba_segments d 
where (d.bytes > 2147483647 
or d.blocks > 2147483647)
order by 1,2;


Execute DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS, except for SYSTEM

Connect to the desired non-CDB, CDB, or PDB.

set pagesize 0
set feedback off
spool TABLESPACE_FIX_SEGMENT_EXTBLKS.SQL
select 'execute DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS ('''||tablespace_name||''');' from dba_tablespaces 
where contents='PERMANENT'
and tablespace_name != 'SYSTEM'
order by tablespace_name;
spool off;
exit

## Remove sql statements from the beginning and end of TABLESPACE_FIX_SEGMENT_EXTBLKS.SQL
## Connect to the desired non-CDB, CDB, or PDB.
## Execute TABLESPACE_FIX_SEGMENT_EXTBLKS.SQL

set echo on; 
@TABLESPACE_FIX_SEGMENT_EXTBLKS.SQL
exit



Execute DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS for SYSTEM

Event 10912 is required to prevent the error: ORA-10911: Locally managed SYSTEM tablespace bitmaps can be modified only under the supervision of Oracle Support

Connect to the desired non-CDB, CDB, or PDB.

alter session set events '10912 trace name context forever, level 1'; 
execute DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS ('SYSTEM');
exit


Verification

It is not possible to verify the execution of the command "DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS ('<tablespace name');".   The change to the data dictionary is recorded in column sys_dba_segs.segment_flags for each segment in the tablespace.  However, the same column and value may be set by the RDBMS without action from a user.   Examples have been found where half of the segments and tablespaces have "bitand(segment_flags, 131072) = 131072" even though "DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS ('<tablespace name');" has not been executed. 

Example query:

select count(*)
from sys_dba_segs
where tablespace_name = 'D_DCP_LMT'
and bitand(segment_flags, 131072) = 131072;

By querying the segments and tablespaces where the segment flag is 131072 before and after the execution of "DBMS_SPACE_ADMIN.TABLESPACE_FIX_SEGMENT_EXTBLKS ('<tablespace name');" the administrator may be confident the change was implemented, but may not achieve 100% verification.   The value of the column sys_dba_segs.segment_flags over time is not understood by Oracle