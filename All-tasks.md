**This is very out of date!** Running "gradle tasks" with ml-gradle applied as a plugin is the right way to get an up-to-date list of tasks added by ml-gradle (or you can look at the [plugin source code](../../blob/master/src/main/groovy/com/marklogic/gradle/MarkLogicPlugin.groovy#L126) where all the tasks are registered). Consider this a representative but not complete list. 

This is a list of all of the tasks registered by ml-gradle as of version 2.0rc5. You can see the same list by running "gradle tasks".

You can also see more details on some of the more [[commonly used tasks|Common-tasks]].

Don't forget that you can also [[write your own tasks|Writing-your-own-management-task]]. 

Ml-gradle Admin tasks
---------------------

mlInit - Perform a one-time initialization of a MarkLogic server; uses the properties 'mlLicenseKey' and 'mlLicensee'

mlInstallAdmin - Perform a one-time installation of an admin user; uses the properties 'mlAdminUsername'/'mlUsername' and 'mlAdminPassword'/'mlPassword'

Ml-gradle Alert tasks
---------------------

mlDeleteAllAlertConfigs - Delete all alert configs, which also deletes all of the actions rules associated with them

mlDeployAlerting - Deploy each alerting resource - configs, actions, and rules - in the configuration directory

Ml-gradle Cluster tasks
-----------------------

mlAddHost - Add host to the cluster; must define 'host', 'hostGroup' (optional), and 'hostZone' (optional) properties

mlDisableSslFips - Disable SSL FIPS across the cluster

mlEnableSslFips - Enable SSL FIPS across the cluster

mlModifyCluster - Modify the properties of the local cluster based on the ml-config/clusters/local-cluster.json file

mlRemoveHost - Remove a host from the cluster; must define 'host' property

mlRestartCluster - Restart the local cluster

Ml-gradle CPF tasks
-------------------

mlDeployCpf - Deploy each CPF resource - domains, pipelines, and CPF configs - in the configuration directory

mlLoadDefaultPipelines - Load default pipelines into a triggers database

mlRedeployCpf - Clears the triggers database and then calls mlDeployCpf; be sure to reload custom triggers after doing this, as they will be deleted as well

Ml-Gradle Data Movement tasks
-----------------------------

mlAddCollections - Add all documents, either in a comma-separated list of collection names specified by the 'whereCollections' property or matching a URI pattern specified by the 'whereUriPattern' property or matching a URIs query specified by the 'whereUrisQuery' property, to a comma-separated list of collection names specified by the 'collections' property; can also set the properties threadCount, batchSize, applyConsistentSnapshot, jobName, and logBatches to configure how the Data Movement QueryBatcher operates.

mlAddPermissions - Add permissions, specified as a comma-separated list of roles and capabilities via the 'permissions' property, to all documents either in the set of collection names specified by the 'collections' property or with URIs matching the pattern specified by the 'whereUriPattern' property or matching a URIs query specified by the 'whereUrisQuery' property; can also set the properties threadCount, batchSize, applyConsistentSnapshot, jobName, and logBatches to configure how the Data Movement QueryBatcher operates.

mlDeleteCollections - Delete all documents in a comma-separated list of collection names specified by the 'collections' property; can also set the properties threadCount, batchSize, applyConsistentSnapshot, jobName, and logBatches to configure how the Data Movement QueryBatcher operates.

mlRemoveCollections - Remove all documents, either in a comma-separated list of collection names specified by the 'whereCollections' property or matching a URI pattern specified by the 'whereUriPattern' property or matching a URIs query specified by the 'whereUrisQuery' property, from a comma-separated list of collection names specified by the 'collections' property; if the values of 'whereCollections' and 'collections' are the same, you only need to specify the 'collections' property; can also set the properties threadCount, batchSize, applyConsistentSnapshot, jobName, and logBatches to configure how the Data Movement QueryBatcher operates.

mlRemovePermissions - Remove permissions, specified as a comma-separated list of roles and capabilities via the 'permissions' property, from all documents either in the set of collection names specified by the 'collections' property or with URIs matching the pattern specified by the 'whereUriPattern' property or matching a URIs query specified by the 'whereUrisQuery' property; can also set the properties threadCount, batchSize, applyConsistentSnapshot, jobName, and logBatches to configure how the Data Movement QueryBatcher operates.

mlSetCollections - Set collections on all documents, either in a comma-separated list of collection names specified by the 'whereCollections' property or matching a URI pattern specified by the 'whereUriPattern' property or matching a URIs query specified by the 'whereUrisQuery' property, to a comma-separated list of collection names specified by the 'collections' property; can also set the properties threadCount, batchSize, applyConsistentSnapshot, jobName, and logBatches to configure how the Data Movement QueryBatcher operates.

mlSetPermissions - Set permissions, specified as a comma-separated list of roles and capabilities via the 'permissions' property, on all documents in the set of collection names specified by the 'collections' property or with URIs matching the pattern specified by the 'whereUriPattern' property or matching a URIs query specified by the 'whereUrisQuery' property; can also set the properties threadCount, batchSize, applyConsistentSnapshot, jobName, and logBatches to configure how the Data Movement QueryBatcher operates.

Ml-gradle Database tasks
------------------------

mlClearContentDatabase - Deletes all documents in the content database; requires -PdeleteAll=true to be set so you don't accidentally do this

mlClearModulesDatabase - Deletes potentially all of the documents in the modules database; has a property for excluding documents from deletion

mlClearSchemasDatabase - Deletes all documents in the schemas database

mlClearTriggersDatabase - Deletes all documents in the triggers database

mlDeployDatabases - Deploy each database, updating it if it exists, in the configuration directory

mlMergeContentDatabase - Merge the database named by mlAppConfig.contentDatabaseName

mlMergeDatabase - Merge the database named by the project property dbName; e.g. gradle mlMergeDatabase -PdbName=my-database

mlReindexContentDatabase - Reindex the database named by mlAppConfig.contentDatabaseName

mlReindexDatabase - Reindex the database named by the project property dbName; e.g. gradle mlReindexDatabase -PdbName=my-database

mlSetContentUpdatesAllowed - Sets updated-allowed on each primary forest for the content database; must set the mode via e.g. -Pmode=flash-backup

Ml-gradle Deploy tasks
----------------------

mlDeploy - Deploys all application resources in the configuration directory and allows for additional steps via 

mlPostDeploy.dependsOn. Use -Pignore to specify a comma-delimited list of short class names of ml-app-deployer command classes to ignore while deploying.

mlPostDeploy - Add dependsOn to this task to add tasks at the end of mlDeploy

mlPostUndeploy - Add dependsOn to this task to add tasks at the end of mlUndeploy

mlRedeploy - Clears the modules database and then deploys the application

mlUndeploy - Undeploys all application resources in the configuration directory and allows for additional steps via mlPostUndeploy.dependsOn

Ml-gradle Development tasks
---------------------------
mlCreateResource - Create a new resource extension in the modules services directory; use -PresourceName and -PresourceType to set the resource name and type (either xqy or sjs)

mlCreateTransform - Create a new transform in the modules transforms directory; use -PtranssformName and -PtransformType to set the transform name and type (xqy, xsl, or sjs)

mlExportResources - Export resources based on a properties file specified via -PpropertiesFile, -Pprefix, or -Pregex; use -PincludeTypes to select resource types to export via a comma-delimited string; use -PexportPath to specify where to export resources to

mlNewProject - Run a wizard for creating a new project, which includes running mlScaffold

mlPrepareRestApiDependencies - Downloads (if necessary) and unzips in the build directory all mlRestApi dependencies

mlScaffold - Generate project scaffold for a new project

Ml-gradle Entity Services tasks
-------------------------------

mlGenerateModelArtifacts - Generate model artifacts for the Entity Services models in the default directory of ./data/entity-services

Ml-gradle Flexible Replication tasks
------------------------------------

mlDeleteAllFlexrepConfigs - Delete all Flexrep configs and their associated targets

mlDeployFlexrep - Deploy Flexrep configs and targets in the configuration directory

mlDeployFlexrepAtPath - Deploy all Flexrep resources in a directory under ml-config/flexrep with a name matching the property mlFlexrepPath

mlDisableAllFlexrepTargets - Disable every target on every flexrep config

mlEnableAllFlexrepTargets - Enable every target on every flexrep config

Ml-gradle Forest tasks
----------------------

mlConfigureForestReplicas - Deprecated - configure forest replicas via the command.forestNamesAndReplicaCounts map

mlDeleteForestReplicas - Deprecated - delete forest replicas via the command.forestNamesAndReplicaCounts map

mlDeployCustomForests - Deploy custom forests as defined in subdirectories of the forests configuration directory

mlDeployForestReplicas - Prefer this over mlConfigureForestReplicas; it does the same thing, but uses the ConfigureForestReplicasCommand that is used by mlDeploy

Ml-gradle General tasks
-----------------------

mlPrintCommands - Print information about each command used by mlDeploy and mlUndeploy

Ml-gradle Group tasks
---------------------

mlDeployGroups - Deploy each group, updating it if it exists, in the configuration directory

mlSetTraceEvents - Set trace events via a comma-delimited string - e.g. -Pevents=event1,event2

Ml-gradle Mimetypes tasks
-------------------------

mlDeployMimetypes - Deploy each mimetype, updating it if it exists, in the configuration directory

Ml-gradle Modules tasks
-----------------------

mlDeleteModuleTimestampsFile - Delete the properties file in the build directory that keeps track of when each module was last loaded

mlLoadModules - Loads modules from directories defined by mlAppConfig or via a property on this task

mlReloadModules - Reloads modules by first clearing the modules database and then loading modules

mlWatch - Run a loop that checks for new/modified modules every second and loads any that it finds

Ml-gradle qconsole tasks
------------------------

mlExportWorkspaces - Export workspaces from qconsole

mlImportWorkspaces - Import workspaces into qconsole

Ml-gradle Roxy tasks
--------------------

mlRoxyMigrateBuildSteps - Migrate build steps from deploy/app_specific.rb into custom Gradle tasks. Use -ProxyProjectPath to define the location of your Roxy project, and -PappSpecificPath to define a path other than deploy/app_specific.rb

mlRoxyMigrateFiles - Migrate Roxy source files into this Gradle project. Use -ProxyProjectPath to define the location of your Roxy project.

mlRoxyMigrateProject - Run all tasks for migrating a Roxy project into this Gradle project. Use -ProxyProjectPath to define the location of your Roxy project.

mlRoxyMigrateProperties - Migrate Roxy properties into the gradle.properties file in this project. Use -ProxyProjectPath to define the location of your Roxy project.

Ml-gradle Schemas tasks
-----------------------

mlLoadSchemas - Loads special-purpose data into the schemas database (XSD schemas, Inference rules, and [MarkLogic 9] Extraction Templates)

mlReloadSchemas - Clears schemas database then loads special-purpose data into the schemas database (XSD schemas, Inference rules, and [MarkLogic 9] Extraction Templates)

Ml-gradle Security tasks
------------------------

mlDeployAmps - Deploy each amp, updating it if it exists, in the configuration directory

mlDeployCertificateAuthorities - Deploy each certificate authority, updating it if it exists, in the configuration directory

mlDeployCertificateTemplates - Deploy each certificate template, updating it if it exists, in the configuration directory

mlDeployExternalSecurity - Deploy external security configurations, updating each if it exists, in the configuration directory

mlDeployPrivileges - Deploy each privilege, updating it if it exists, in the configuration directory

mlDeployProtectedCollections - Deploy each protected collection, updating it if it exists, in the configuration directory

mlDeployRoles - Deploy each role, updating it if it exists, in the configuration directory

mlDeploySecurity - Deploy each security resource, updating it if it exists, in the configuration directory

mlDeployUsers - Deploy each user, updating it if it exists, in the configuration directory

mlUndeployAmps - Undeploy (delete) each amp in the configuration directory

mlUndeployCertificateTemplates - Undeploy (delete) each certificate template in the configuration directory

mlUndeployExternalSecurity - Undeploy (delete) each external security configuration in the configuration directory

mlUndeployPrivileges - Undeploy (delete) each privilege in the configuration directory

mlUndeployProtectedCollections - Undeploy (delete) each protected collection in the configuration directory

mlUndeployRoles - Undeploy (delete) each role in the configuration directory

mlUndeploySecurity - Undeploy (delete) all security resources in the configuration directory

mlUndeployUsers - Undeploy (delete) each user in the configuration directory

Ml-gradle Server tasks
----------------------

mlDeployServers - Updates the REST API server (if it exists) and deploys each other server, updating it if it exists, in the configuration directory 

mlUndeployOtherServers - Delete any non-REST API servers (e.g. ODBC and XBC servers) defined by server files in the configuration directory

Ml-gradle Shell tasks
---------------------

mlShell - Run groovysh with MarkLogic-specific support built in

Ml-gradle SQL tasks
-------------------

mlDeployViewSchemas - Deploy each SQL view schema, updating it if it exists, in the configuration directory

Ml-gradle Task tasks
--------------------

mlDeleteAllTasks - Delete all scheduled tasks in the cluster

mlDeployTasks - Deploy each scheduled task, updating it if it exists, in the configuration directory

mlUndeployTasks - Undeploy (delete) each scheduled task in the configuration directory

mlWaitForTaskServer - Wait for the task server to not have any requests in progress

Ml-gradle Temporal tasks
------------------------

mlDeployTemporal - Deploy temporal configuration. Note that (currently) you can't update the temporal configuration (collection properties and LSQT properties excepted)

Ml-gradle Trigger tasks
-----------------------

mlDeployTriggers - Deploy each trigger, updating it if it exists, in the configuration directory
