# Analyzing CodingSpectator data

## Generate the CSV report

Use the `edu.illinois.codingspectator.logstocsv` program to generate the CSV file.

## Import the CSV into a database

Perform the following steps to import the CSV into the database:

1. `cd CodingSpectator/plug-ins/edu.illinois.codingspectator.csvtosql/ant`.
1. `ant clean; ant`
1. `cd bin`
1. `CS_CSV="/path/to/logs.csv" java -XX:MaxPermSize=512m -Xms40m -Xmx20G -jar csvtosql.jar`

## Running SQL scripts

Follow the steps below to interact with the database from commond line. I found the following instructions on the [web](http://www.stevencharlesrobinson.com/sites/scrobinson.nsf/docs/Running%20the%20HSQL%20interactive%20command%20line%20tool).

1. Get `sqltool.jar` and `hsqldb.jar` from `CodingSpectator/plug-ins/org.hsqldb/ant/downloads/hsqldb-2.2.6/hsqldb/lib/`.
1. `cd CodingSpectator/plug-ins/edu.illinois.codingspectator.csvtosql/ant/bin`
1.  Get the Eclipse UDC data file from our private CodingSpectator SVN directory under Experiment/UDCData/commands.csv and copy it into this directory.
1. `java -XX:MaxPermSize=512m -Xms40m -Xmx20G -jar sqltool.jar --rcFile ../../hsqldb/sqltool.rc db_file`
1. A prompt would appear after successfully connecting (this could take several minutes depending on the size of the database).
1. Enter `\i /path/to/CodingSpectator/scripts/sql-script.sql`