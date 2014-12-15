#Machine characteristics

#Software settings
## DB2 configuration
* Intraparallelism was turned on (INTRA_PARALLEL = Yes in DBM CFG)
* Degree of parallelism set to ANY (DFT_DEGREE = ANY in DB CFG)
* Default query optimization class set to 7 (DFT_QUERYOPT = 7 in DB CFG)
* Number of secondary log files set to 200 (LOGSECOND=200 in DB CFG)
* Log file size set to 20,000 (LOGFILSIZ=20000 in DB CFG).

Known problems and workarounds:
* DB2 has a self tuning feature to automatically adjust its resource usage based on the machine characteristics and workloads.  This works well, but the system needs several runs with a query workload before it performs well.
* DB2 has a known problem with statistics for URIs that are longer than 32 characters.  URIs are long, and the statistics used by the optimizer get very confused when the URIs are truncated to 32 characters.  We have typically reversed URIs (and their subsequent queries) to work around this problem.

##PostgreSQL configuration

#LUBM 100M

