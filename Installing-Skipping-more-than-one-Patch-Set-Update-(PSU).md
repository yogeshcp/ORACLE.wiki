To reduce security risk and improve the stability of the database, Cerner recommends clients install the current or previous Oracle Patch Set Update (PSU) available from Cerner.   Cerner's installation instructions for a set of patches, including a PSU and related interim and overlay patches, will contain details on how to install the set of patches with the two prior sets of patches, but not more than that.  Suggestions on how to install more than one set of patches, when the starting PSU is prior to the two previous PSU releases, will be given in this document. 

The following image is an example of the PSUs supported by Cerner where you're starting on the left PSU moving to the current PSU on the right, with a total of five PSUs.  The example is only current as of April 2016, but the same concepts may be applied to future Oracle Patch Set Updates.  There is a gap in the PSU version numbers between 11204.4 and 11204.7, since Cerner did not validate versions 11204.5 and 11204.6. 

The recommended path from start to finish is to install each PSU or to install every other PSU, as indicated by the following image.
![psu_path](https://github.com/yogeshcp/ORACLE/assets/28712041/8b14f8ca-83ea-45d4-a4bd-c6efa3c8542d)

If more than one PSU is skipped, as indicated by the following image, the standard wiki pages containing the installation instructions for each PSU will be insufficient.

 ![psu_NOskip](https://github.com/yogeshcp/ORACLE/assets/28712041/e64cb030-294d-4ea7-8b02-7441527de24a)


Oracle Patch Set Updates are cumulative.   This makes it possible to skip multiple PSUs between the starting version and the current version. 

    The issue is that the additional interim patches that are recommended for use with Cerner Millennium are not cumulative and often conflict with a PSU. 
    Patches that conflict with a PSU may become overlay patches which require a PSU or set of PSUs as a prerequisite to installing them.  Patches that conflict with a PSU may be merged into a future PSU and must be deinstalled (rolled back) as a prerequisite to installing the new PSU.   
    If additional interim and overlay patches do not need to be applied to a specific software type/home, then just the final PSU may be applied to that home.   This condition is possible for the GRID or CLIENT software, but must be evaluated for each start and end state in the environment.   This condition is unlikely to be true for the RDBMS software/home. This evaluation should be done by the DBA or consulting equivalent.  Just examining the software types in the table of each installation document may not be sufficient.   If there is any doubt about the process, then use the recommended process of installing every other PSU and related patches.

 

If you are very familiar with Oracle's patching method, it is possible to merge the instructions for installing multiple sets of patches into a single process.  This may be difficult and creates the risk of errors and missing patches at the end of the process.  If there is any doubt about the process, then use the recommended process of installing every other PSU and related patches.

 

Cerner's suggestion is to still follow the standard instructions, while skipping no more than one set of patches, by using a separate staging area for each set of patches.   This will eliminate the possibility of overlaying patch components.  The example staging area names in the installation guides follow this suggestion by using the PSU version in the name of the staging area (i.e. /u01/patches/112048, /u01/patches/11204_160419).  

 

Installing more than one set also introduces additional ordering options in a clustered environment.  You could follow the standard instructions of installing one set of patches on each node of a cluster before starting with the next set of patches.  This would introduce additional GRID and DB failover events.  The recommended option is to install all patches from all sets of patches on a single node of a cluster before moving on to the next node of the cluster.  This would reduce GRID and DB failover events.  This would require the user to switch between multiple wiki pages or merge the instructions into a custom process/document prior to starting the patching event. 

 

Following is a high level example of starting with release 11.2.0.4.4, applying the set of patches for 11.2.0.4.8, and applying the set of patches for 11.2.0.4.160419.   The sets of patches for 11.2.0.4.7 and 11.2.0.4.160119 are skipped, but are still installed by following the instructions for 11.2.0.4.8 and 11.2.0.4.160419.

    Create the staging directory /u01/patches/112048 and subdirectories.
    Download the set of patches for 112048
    Unzip the patches into /u01/patches/112048
    Create the staging directory /u01/patches/11204_160419 and subdirectories.
    Download the set of patches for 11204_160419
    Unzip the patches into /u01/patches/11204_160419
    Stop applications accessing the Oracle software on node1
    Rollback and apply all patches in the set that includes PSU 11.2.0.4.8 on node1
    Rollback and apply all patches in the set that includes PSU 11.2.0.4.160419 on node1
    Start applications that access the Oracle software on node1
    Stop applications accessing the Oracle software on node2
    Rollback and apply all patches in the set that includes PSU 11.2.0.4.8 on node2
    Rollback and apply all patches in the set that includes PSU 11.2.0.4.160419 on node2
    Start applications that access the Oracle software on node2
    Execute post-installation steps for each interim/overlay patch (i.e. postinstall.sql) and for the last PSU (catbundle) for each database. 