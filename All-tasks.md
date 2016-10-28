**This is very out of date!** Running "gradle tasks" with ml-gradle applied as a plugin is the right way to get an up-to-date list of tasks added by ml-gradle (or you can look at the [plugin source code](https://github.com/rjrudin/ml-gradle/blob/master/src/main/groovy/com/marklogic/gradle/MarkLogicPlugin.groovy#L126) where all the tasks are registered). Consider this a representative but not complete list. 

This is a list of all of the tasks registered by ml-gradle as of version 2.0rc5. You can see the same list by running "gradle tasks".

You can also see more details on some of the more [commonly used tasks](https://github.com/rjrudin/ml-gradle/wiki/Common-tasks).

Don't forget that you can also [write your own tasks](https://github.com/rjrudin/ml-gradle/wiki/Writing-your-own-management-task). 

Ml-gradle Admin tasks
---------------------


mlInit - Perform a one-time initialization of a MarkLogic server

mlInstallAdmin - Perform a one-time installation of an admin user

Ml-gradle Alert tasks
---------------------

mlDeleteAllAlertConfigs - Delete all alert configs, which also deletes all of the actions rules associated with them

mlDeployAlerting - Deploy each alerting resource - configs, actions, and rules - in the configuration directory

Ml-gradle Cluster tasks
-----------------------

mlDisableSslFips - Disable SSL FIPS across the cluster

mlEnableSslFips - Enable SSL FIPS across the cluster

mlRestartCluster - Restart the cluster


Ml-gradle CPF tasks
-------------------

mlDeployCpf - Deploy each CPF resource - domains, pipelines, and CPF configs - in the configuration directory

mlLoadDefaultPipelines - Load default pipelines into a triggers database

mlRedeployCpf - Clears the triggers database and then calls mlDeployCpf; be sure to reload custom triggers after doing this, as they will be deleted as well

Ml-gradle Database tasks
------------------------

mlClearContentDatabase - Deletes all documents in the content database; requires -PdeleteAll=true to be set so you don't accidentally do this

mlClearModulesDatabase - Deletes potentially all of the documents in the modules database; has a property for excluding documents from deletion

mlClearSchemasDatabase - Deletes all documents in the schemas database

mlClearTriggersDatabase - Deletes all documents in the triggers database

mlDeployDatabases - Deploy each database, updating it if it exists, in the configuration directory

Ml-gradle Deploy tasks
----------------------

mlDeploy - Deploys all application resources in the configuration directory and allows for additional steps via mlPostDeploy.dependsOn

mlPostDeploy - Add dependsOn to this task to add tasks at the end of mlDeploy

mlPostUndeploy - Add dependsOn to this task to add tasks at the end of mlUndeploy

mlRedeploy - Clears the modules database and then deploys the application

mlUndeploy - Undeploys all application resources in the configuration directory and allows for additional steps via mlPostUndeploy.dependsOn


Ml-gradle Development tasks
---------------------------

mlCreateResource - Create a new resource extension in the modules services directory

mlCreateTransform - Create a new transform in the modules transforms directory

mlPrepareRestApiDependencies - Downloads (if necessary) and unzips in the build directory all mlRestApi dependencies

mlScaffold - Generate project scaffold for a new project


Ml-gradle Flexible Replication tasks
------------------------------------

mlDeleteAllFlexrepConfigs - Delete all Flexrep configs and their associated targets

mlDeployFlexrep - Deploy Flexrep configs and targets in the configuration directory

mlDisableAllFlexrepTargets - Disable every target on every flexrep config

mlEnableAllFlexrepTargets - Enable every target on every flexrep config

Ml-gradle Forest tasks
----------------------

mlConfigureForestReplicas - Deprecated - configure forest replicas via the command.forestNamesAndReplicaCounts map

mlDeleteForestReplicas - Delete forest replicas via the command.forestNamesAndReplicaCounts map

mlDeployForestReplicas - Prefer this over mlConfigureForestReplicas; it does the same thing, but uses the ConfigureForestReplicasCommand that is used by mlDeploy

Ml-gradle General tasks
-----------------------

mlPrintCommands - Print information about each command used by mlDeploy and mlUndeploy

Ml-gradle Group tasks
---------------------

mlDeployGroups - Deploy each group, updating it if it exists, in the configuration directory

Ml-gradle Mimetypes tasks
-------------------------

mlDeployMimetypes - Deploy each mimetype, updating it if it exists, in the configuration directory

Ml-gradle Modules tasks
-----------------------

mlDeleteModuleTimestampsFile - Delete the properties file in the build directory that keeps track of when each module was last loaded

mlLoadModules - Loads modules from directories defined by mlAppConfig or via a property on this task

mlReloadModules - Reloads modules by first clearing the modules database and then loading modules

mlWatch - Run a loop that checks for new/modified modules every second and loads any that it finds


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

Ml-gradle SQL tasks
-------------------

mlDeployViewSchemas - Deploy each SQL view schema, updating it if it exists, in the configuration directory

Ml-gradle Task tasks
--------------------

mlDeleteAllTasks - Delete all scheduled tasks in the cluster

mlDeployTasks - Deploy each scheduled task, updating it if it exists, in the configuration directory

mlUndeployTasks - Undeploy (delete) each scheduled task in the configuration directory

Ml-gradle Trigger tasks
-----------------------

mlDeployTriggers - Deploy each trigger, updating it if it exists, in the configuration directory
