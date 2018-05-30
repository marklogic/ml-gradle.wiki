ml-gradle provides two primary ways for creating forests and replicas:

1. A "payload-driven" way, where you create the exact payloads for all of the primary forests and replica forests you want for a particular database. Tedious, but effective. 
1. A "property-driven" way, where several properties are available to configure the number and properties of forests and replicas. ml-gradle uses these properties to build forest payloads dynamically. 

The payload-driven way means any forest configuration is possible, but it's also much more tedious than simply setting a handful of properties. The two approaches are described below.

## Payload-driven

This approach is simple and is shown in this [sample project](https://github.com/marklogic-community/ml-gradle/tree/master/examples/custom-forests-and-replicas-project). For each database that you want to create forests for by defining all of the forest payloads, you create an ml-config/forests/(name of database)/(any-filename-you-want).json file. As shown in the sample project, you can put many forest payloads into one file. 

## Properties-driven

This is the preferred approach - the payload-driven approach exists only when the set of available properties can't be used to meet your use case (and if you run into this problem, please file an issue to identify it). 

The [Database and forest section](https://github.com/marklogic-community/ml-gradle/wiki/Property-reference#database-and-forest-properties) of the Property Reference page covers all of the properties, with version 3.2.0 adding a number of them. The bullets below provide a little more detail about which properties you'll want to use and when:

1. To set how many forests are created on each host, use mlForestsPerHost. New in 3.7.0 - you can specify multiple data directories per host for a database; if you do this, then mlForestsPerHost will really specify the number of forests per data directory per host. So if you have a value of 2 for a database and 3 data directories for a database, you'll end up with 6 forests on a host. 
1. To specify that forests should only be created on one host for certain databases, use mlDatabaseNamesWithForestsOnOneHost. 
1. To specify which hosts forests should be created on for certain databases, use mlDatabaseHosts. 
1. New in 3.3.0 - to specify which groups' hosts forests should be created on for certain databases, use mlDatabaseGroups. This takes precedence over mlDatabaseHosts, in the event that a database has an entry in both properties. 
1. To set default data/fast/large directories for all forests, regardless of the database, use mlForestDataDirectory, mlForestFastDataDirectory, and mlForestLargeDataDirectory.
1. To set data/fast/large directories for specific databases (thus overriding the above properties), use mlDatabaseDataDirectories, mlDatabaseFastDataDirectories, and mlDatabaseLargeDataDirectories. New in 3.7.0 - you can specify multiple data directories per database. 
1. To create forest replicas for specific databases, use mlDatabaseNamesAndReplicaCounts. 
1. To set default data/fast/large directories for all replica forests, regardless of the database, use mlReplicaForestDataDirectory, mlReplicaForestFastDataDirectory, and mlReplicaForestLargeDataDirectory. 
1. To set data/fast/large directories for replicas for specific databases (thus overriding the above properties), use mlDatabaseReplicaDataDirectories, mlDatabaseReplicaFastDataDirectories, and mlDatabaseReplicaLargeDataDirectories. 

## Previewing forest creation

New in 3.7.0 - you can use the mlPrintForestPlan task to see what forests and replicas will be created for a database before the database is created (there's not yet support for seeing what replicas will be created for a database that already exists - if that's of interest, please file an issue!):

    gradle -Pdatabase=my-database mlPrintForestPlan

This task will use all of the above configuration properties to determine what forests and replicas will be created when you run "mlDeploy" (or via a combination of "mlDeployDatabases" and "mlConfigureForestReplicas"). 