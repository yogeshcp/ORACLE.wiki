
Background:

Database maintenance activity on A/A/A nodes cause PD and IF incident because RAC service not configured for all the available instance due to this Client reporting severe slowness on system and are not functional.

Overview:

This wiki is for DBA's to do the pre-check for offline RAC service and checking the existing RAC service configuration, wherever it is defined before doing any rolling DB event to make sure all the applications reconnects to available instance during rolling maintenance activity. Please perform below checks on database nodes to have flawless events.

RAC Service status check on any one of Active/Active/Active database server.
[oracle]
       export ORACLE_HOME=/u01/grid/oracle/product/11.2.0.4/grid
       $ORACLE_HOME/bin/crsctl stat res -t

Check for Offline RAC Services
[oracle] 

Option 1:          

       export GRID_HOME=/u01/grid/oracle/product/11.2.0.4/grid

       $GRID_HOME/bin/crsctl stat res -w "STATE = OFFLINE" -t

Option 2:

        $GRID_HOME/bin/crsctl stat res -w '(TYPE = ora.service.type) and (STATE = OFFLINE)' |grep NAME= | awk -F\= '{print $2}' |grep \.<Database name>\.

 Example: 

       $GRID_HOME/bin/crsctl stat res -w '(TYPE = ora.service.type) and (STATE = OFFLINE)' |grep NAME= | awk -F\= '{print $2}' |grep \.p1284\.
 
RAC service configuration for available and preferred instance
[oracle] 
 $ORACLE_HOME/bin/srvctl config service -d <database_name> -s <service_name>

Example: $ORACLE_HOME/bin/srvctl config service -d p197 -s scp84_p197

RAC service status
[oracle] 
$ORACLE_HOME/bin/srvctl status service -d <Database name> -s <Service_name>
Example:
$ORACLE_HOME/bin/srvctl status service -d p197 -s scp84_p197
Output
 Service scp84_p197 is running on instance(s) p1971,p1972,p1973,p1974

Fail over the RAC service to available instance.
[oracle]   
 $ORACLE_HOME/bin/srvctl stop instance -d <database name> -i <instance name> -f
   Example:
 $ORACLE_HOME/bin/srvctl stop instance -d p0713 -i p07133 -f

Relocation of RAC service to another instance
[oracle]
 $ORACLE_HOME/bin/srvctl relocate service -d <db_name> -s <service_name> -i <instance_name1> -t <instance_name2>
Example:
 $ORACLE_HOME/bin/srvctl relocate service -d p1284 -s cust_p1284 -i p12841 -t p12842

Starting the RAC service
[oracle]   
$ORACLE_HOME/bin/srvctl start service -d <database> -s <service_name>
Example:
$ORACLE_HOME/bin/srvctl start service -d p197 -s scp84_p197

Modify the RAC Service
[oracle] 
$ORACLE_HOME/bin/srvctl modify service -s <service_name> -d <db_name> -n -i <preferred_instance> -a <available_instance>
Example:

$ORACLE_HOME/bin/srvctl modify service -s cust_rpt_p1805 -d p1805 -n -i p18056 -a p18055

Monitoring the database connections from SCP server
[SQL Prompt]
Run the queries in the attached file to monitor connections by SCP server and by service group.  Also run the query to see the distribution of connections and the query for connections not using their specified service. 

     Services Monitoring Queries.txt

Verify Infiniband Hardware configuration
[root]

Linux 7 does not support the RDS protocol typically used in Oracle RAC configurations with Infiniband hardware.To determine if the system has Infiniband (Mellanox) hardware installed, execute the following command as root user
    
Command:
      lspci | grep Mellanox
 Example of command output
       04:22:27 /home/oracle: lspci | grep Mellanox
       04:00.0 Ethernet controller: Mellanox Technologies MT27710 Family [ConnectX-4 Lx]
       04:00.1 Ethernet controller: Mellanox Technologies MT27710 Family [ConnectX-4 Lx]
       05:00.0 Network controller: Mellanox Technologies MT27520 Family [ConnectX-3 Pro]
       08:00.0 Ethernet controller: Mellanox Technologies MT27710 Family [ConnectX-4 Lx]
       08:00.1 Ethernet controller: Mellanox Technologies MT27710 Family [ConnectX-4 Lx]

Step to check the SSH connectivity during the activity. run command from root user
[root] 
Command:
       For 5 node RAC
       for i in {1..5}; do echo <hostname>1$i;ssh <hostname>1$i uname -r ;done
     
Example1 for  5 node RAC
       for i in {1..5}; do echo chpindb1$i;ssh chpindb1$i uname -r ;done
      
Example2 for 7 node RAC
        for i in {1..7}; do echo ihcutdb2$i;ssh ihcutdb2$i uname -r ;done
Command output
        # for i in {1..7}; do echo ihcutdb2$i;ssh ihcutdb2$i uname -r ;done
        ihcutdb21
        2.6.32-696.6.3.el6.x86_64
        ihcutdb22
        2.6.32-696.6.3.el6.x86_64
        ihcutdb23
        2.6.32-696.6.3.el6.x86_64
        ihcutdb24
        2.6.32-696.6.3.el6.x86_64
        ihcutdb25
        2.6.32-696.6.3.el6.x86_64
        ihcutdb26
        2.6.32-696.18.7.el6.x86_64
        ihcutdb27
        2.6.32-696.18.7.el6.x86_64

Note: If hostname is not reflecting then there will be issue with network or ssh

Step to check the InfiniBand connectivity during the activity before starting up the instance on any one of RAC instance.
[root] 
      
Command:
        for h in <hostname1>-rac <hostname2>-rac <hostname3>-rac <hostname4>-rac <hostname5>-rac; do echo $h; rds-ping -c 1 $h; done
       
Example1:
        for h in ihcutdb21-rac ihcutdb22-rac ihcutdb23-rac ihcutdb24-rac ihcutdb25-rac ihcutdb26-rac ihcutdb27-rac; do echo $h; rds-ping -c 1 $h; done
       
Example2:
        for h in chpindb11-rac chpindb12-rac chpindb13-rac chpindb14-rac chpindb15-rac; do echo $h; rds-ping -c 1 $h; done
 
Command Output
root@ihcutdb27 04:16 AM
        # for h in ihcutdb21-rac ihcutdb22-rac ihcutdb23-rac ihcutdb24-rac ihcutdb25-rac ihcutdb26-rac ihcutdb27-rac; do echo $h; rds-ping -c 1 $h; done
        ihcutdb21-rac
        1: 182 usec
        ihcutdb22-rac
        1: 254 usec
        ihcutdb23-rac
        1: 68 usec
        ihcutdb24-rac
        1: 67 usec
        ihcutdb25-rac
        1: 101 usec
        ihcutdb26-rac
        1: 83 usec
        ihcutdb27-rac
        1: 67 usec
       
Note: If rds-ping is not happening to any one of the Db nodes then you need to contact Oncall DBA and Oracle support,  if you still proceed with starting the instance then any one of the instances in the RAC will be evicted.

Supporting document
       
        11gR2 RAC Service Not Failing Over To Other Node When Instance Is Shut Down (Doc ID 1324574.1)
