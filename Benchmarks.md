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
LUBM is a benchmark designed to test OWL reasoners, and tests whether systems can perform OWL-DL reasoning.  Because the Quetzal libraries support only the OWL-QL profile, we *expanded* the LUBM queries using the ontology.  Queries can be found [here](https://github.com/juliandolby/quetzal/wiki/LUBM-Queries).  The table below shows query performance in milliseconds averaged across 10 runs of the query (the first run is discarded, mean times are computed for the remaining 9 runs).  Both systems (DB2 and PostgreSQL were given the opportunity to 'self tune' by warm up runs prior to this measurement.  Standard deviations are in parentheses.

| Query    |      DB2          |  PostgreSQL |
|----------|------------------:|------------:|
| Q1       |  42.28 (3.79)     |             |
| Q2       |  7216.00 (1169.22)|             |
| Q3       | 29.57 (2.68)      |             |
| Q4       | 1482.14 (153.15)  |             |
| Q5       |  81.14 (7.81)     |             |
| Q6       |  26290.1 (2387.09)|             |
| Q7       | 41.28 (4.20)      |             |
| Q8       | 433.86 (42.0)     |             |
| Q9       | 8642 (750.77)     |             |
| Q10      | 30.43 (3.03)      |             |
| Q13      | 99.71 (9.68)      |             |
| Q14      | 10671.4 (1031.82) |             |