The tables below show all available properties for configuring ml-gradle as of version 2.8.0. This page is based on the 
[factory class in ml-app-deployer](https://github.com/marklogic-community/ml-app-deployer/blob/master/src/main/java/com/marklogic/appdeployer/DefaultAppConfigFactory.java) that reads properties from a property source object (the PropertySource interface exists to hide where the properties come from - in ml-gradle, they come from the Gradle Project class, whereas in other environments, using system properties or a java.util.Properties may be desired).

# General properties

These properties are used by a variety of tasks and commands. 

| Property  | Description |
| --- | --- |
| mlAppName | Application name that is used as a prefix for creating a variety of resources, such as a REST API server and a content database. No default value. |
| mlHost | The MarkLogic host that requests should be sent to. Defaults to localhost. |
| mlPassword | The password for the user defined by mlUsername. Defaults to admin. |
| mlUsername | The default MarkLogic username for any call to MarkLogic. Defaults to admin. Depending on the task, can be overridden by mlRestAdminUsername, mlManageUsername, or mlAdminUsername. |

# Additional connection properties

It is rare that you'll need to modify these, but just in case:

| Property  | Description |
| --- | --- |
| mlAdminHost | Specifies the host to connect to for admin-required operations. If not specified, mlHost is used. No default value. |
| mlAdminPort | Specifies the port for the Admin server in MarkLogic. Defaults to 8001. |
| mlAdminScheme | New in 2.7.0 - specifies the scheme - http or https - to use when connecting to the Admin server. Defaults to http. |
| mlAppServicesPort | Specifies the port for the AppServices server in MarkLogic. Used for loading modules via XCC. Defaults to 8000. |
| mlManageHost | Specifies the host to connect to for Manage API operations. If not specified, mlHost is used. No default value. |
| mlManagePort | Specifies the port for the Manage server in MarkLogic. Defaults to 8002. |
| mlManageScheme | New in 2.7.0 - specifies the scheme - http or https - to use when connecting to the Manage server. Defaults to http. |

# Additional user properties

These properties are used for specifying different MarkLogic users for different operations. ml-gradle defaults to using mlUsername/mlPassword when any of the below properties are not specified.

| Property  | Description |
| --- | --- |
| mlAdminUsername | MarkLogic user for operations that require the MarkLogic "admin" role. Primarily involves creating additional users and roles via the Management API; once those users are created, they can be used for operations that don't require admin access. No default value. |
| mlAdminPassword | Password for the user specified by mlAdminUsername. No default value. |
| mlManageUsername | MarkLogic user for operations that require the MarkLogic "manage-admin" role. Used for all Management API operations except those that require the admin role; mlAdminUsername is used for those. No default value. |
| mlManagePassword | Password for the user specified by mlManageUsername. No default value. |
| mlRestAdminUsername | MarkLogic user for operations involving a client REST API, such as loading modules. No default value. |
| mlRestAdminPassword | Password for the user specified by mlRestAdminUsername. No default value. |
| mlRestAuthentication | New in 2.7.0 - set this to choose a different authentication, as defined in the Java Client API's Authentication class. Defaults to DIGEST. |


# Resource properties

These properties specify how certain resources are to be deployed. 

| Property  | Description |
| --- | --- |
| mlConfigDir | Deprecated, use mlConfigPath |
| mlConfigPath | Path to the parent directory containing all of the configuration directories. Defaults to src/main/ml-config. |
| mlContentDatabaseName | When a REST API server is created, the content database name will default to "(mlAppName)-content". This property can be used to override that name. No default value. |
| mlContentForestsPerHost | When a content database is created, specifies the number of forests per host for it. Only applied when the database is created via the databases/content-database.json file. Defaults to 3. |
| mlDatabaseNamesAndReplicaCounts | Comma-delimited string of database names and forest replica counts. Useful for when you want to configure failover for a database and you don't need to specify any configuration for the forest replicas other than how many you want for each database. No default value. |
| mlDeleteForests | When a database is deleted via mlUndeploy, controls whether or not forests are deleted. If mlDeleteReplicas is set to true, this has no impact - currently, the forests and their replicas will be deleted together for efficiency reasons (far fewer calls to the Management API). Defaults to true. |
| mlDeleteReplicas | When a database is deleted via mlUndeploy, controls whether primary forests and their replicas are deleted first. Most of the time, you want this set to true as otherwise, the database can't be deleted. Defaults to true. |
| mlFlexrepPath | Specifies the path for Flexrep configuration files. No default value for this property, but Flexrep files by default are expected to be found at "(mlConfigPath)/flexrep". |
| mlGroupName | Specifies the group that group-specific resources should be deployed to, such as scheduled tasks and app servers. Default value is "Default". |
| mlModulesDatabaseName | When a REST API server is created, the modules database name will default to "(mlAppName)-modules". This property can be used to override that name. No default value. |
| mlNoRestServer | New in 2.7.0 - set this to true so that mlDeploy will not create a REST API server by default. No default value. |
| mlReplicaForestDataDirectory | New in 2.8.0 - set this to define the data-directory of forests created dynamically via mlDatabaseNamesAndReplicaCounts. No default value. |
| mlReplicaForestFastDataDirectory | New in 2.8.0 - set this to define the fast-data-directory of forests created dynamically via mlDatabaseNamesAndReplicaCounts. No default value. |
| mlReplicaForestLargeDataDirectory | New in 2.8.0 - set this to define the large-data-directory of forests created dynamically via mlDatabaseNamesAndReplicaCounts. No default value. |
| mlResourceFilenamesToIgnore | Comma-separated list of resource filenames that should be ignored and not deployed. Useful for when different environments require different resources to be deployed. No default value. |
| mlRestPort | If a REST API server is created by default (will be unless mlNoRestServer is set to true), this port number is used for it. No default value. |
| mlSortRolesByDependencies | New in 2.9.0 - set this to "true" or "false" for whether ml-gradle should figure out the order for deploying roles by reading each file and looking at the role dependencies. Defaults to true. You can set this to "false" if you already are ordering your roles based on the name of each role file. |
| mlTestRestPort | If set to above zero, a test REST API server is created using this port number. No default value. |

# Module and schema properties 

These properties specify how modules and schemas should be loaded. 

| Property  | Description |
| --- | --- |
| mlAdditionalBinaryExtensions | Comma-delimited string of extensions for modules that should be loaded as binaries. The [ml-javaclient-util](https://github.com/marklogic-community/ml-javaclient-util) library defines a number of extensions, and this can be used to add more. No default value. |
| mlBulkLoadAssets | Specifies whether or not to load asset modules in bulk - i.e. in one request, which is normally more performant than one request per module. Defaults to true. |
| mlDeleteTestModules | New in 2.9.0 - specifies whether test modules should be deleted or not after modules are loaded. Defaults to false. |
| mlDeleteTestModulesPattern | New in 2.9.0 - specifies the wildcard pattern (used with cts:uri-match) for deleting test modules. Defaults to /test/** |
| mlModulePaths | Comma-separated list of paths for loading modules. Defaults to src/main/ml-modules. |
| mlModulePermissions | Comma-delimited string of role/capability/role/capability/etc that defines permissions for deployed modules. No default value. |
| mlModuleTimestampsPath | Specifies the path to the timestamps file that tasks like mlLoadModules and mlWatch use for knowing whether a module file is new or modified so that modules aren't loaded over and over without any changes. Defaults to build/ml-last-configured-timestamps.properties. |
| mlReplaceTokensInModules | Enables or disables whether tokens will be replaced in module files. This is used to support Roxy-like token substitutions in modules. Also see mlUseRoxyTokenPrefix. Defaults to true. |
| mlSchemasPath | Path to files that should be loaded into the application's schemas database. Defaults to src/main/ml-schemas. |
| mlSimpleSsl | When modules are loaded via the Client REST API, if the app server requires an SSL connection, then setting this property to true will force the simplest SSL connection to be created (a simple SSL context and 'ANY' hostname verifier). No default value. |
| mlStaticCheckAssets | Specifies whether or not to statically check asset modules after they're loaded. Defaults to false. |
| mlStaticCheckLibraryAssets | Specifies whether or not to attempt to statically check asset library modules after they're loaded. If mlStaticCheckAssets is true and this is false, then no errors will be thrown for library modules. Defaults to false. |
| mlUseRoxyTokenPrefix | When mlReplaceTokensInModules is set to true, then if this is true as well, tokens in modules are expected to start with "@ml.". If you do not want this behavior, set this property to false. Defaults to true. |

# Entity Services properties 

These properties specify how Entity Services models should be processed. 

| Property  | Description |
| --- | --- |
| mlGenerateDatabaseProperties | Whether or not to generate database properties. Defaults to true. |
| mlGenerateExtractionTemplate | Whether or not to generate an extraction template. Defaults to true. |
| mlGenerateInstanceConverter | Whether or not to generate instance converters. Defaults to true. |
| mlGenerateSchema | Whether or not to generate a schema. Defaults to true. |
| mlGenerateSearchOptions | Whether or not to generate search options. Defaults to true. |
| mlInstanceConverterPath | Directory path for instance converters, relative to mlModulePaths. Defaults to ext/entity-services. |
| mlModelsPath | Directory path for Entity Services models. Defaults to data/entity-services. |

