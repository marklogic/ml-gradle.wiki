As of version 2.7.0, the mlExportResources task can be used to export one or more resources via the Manage API. This task is largely based on the [APIs in ml-app-deployer](https://github.com/marklogic-community/ml-app-deployer/tree/dev/src/main/java/com/marklogic/appdeployer/export). 

## Supported resources

In version 2.7.0, support is provided for exporting the following resources:

1. Servers, which by default exports the content-database and modules-database attached to each server.
1. Databases, which by default exports the forests attached to the database (but not yet the triggers, schemas, or security databases, as those sometimes are the default ones that probably aren't worth exporting).
1. Forests, though it's much more likely to just export the databases that forests are attached to.
1. Scheduled tasks
1. Users, roles, and privileges

More resources will be supported in future versions - the goal in 2.7.0 is to get something basic in place and get feedback on it and how it's used.

## Selecting what to export 

mlExportResources provides multiple options for specifying resources to export - each is specified via a Gradle property flag on the command line. 

You can export resources whose name starts with a prefix:

    gradle -Pprefix=myapp mlExportResources

You can export resources whose name matches a prefix:

    gradle -Pregex=.*myapp.* mlExportResources

