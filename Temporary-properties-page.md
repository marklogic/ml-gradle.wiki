Table example


| Property  | Description |
| --- | --- |
| mlUsername | The default MarkLogic username for any call to MarkLogic. Defaults to admin. |
| mlPassword | The default MarkLogic password for any call to MarkLogic. Defaults to admin. |
| mlAppName | Application name that is used as a prefix for creating a variety of resources, such as a REST API server and a content database. No default value. |
| mlConfigDir | Deprecated, use mlConfigPath |
| mlConfigPath | Path to the parent directory containing all of the configuration directories. Defaults to src/main/ml-config. |
| mlSchemasPath | Path to files that should be loaded into the application's schemas database. Defaults to src/main/ml-schemas. |
| mlHost | The MarkLogic host that requests should be sent to. Defaults to localhost. |
| mlNoRestServer | Set this to true so that mlDeploy will not create a REST API server by default. No default value. |
| mlRestPort | If a REST API server is created by default (will be unless mlNoRestServer is set to true), this port number is used for it. No default value. |
| mlTestRestPort | If set to above zero, a test REST API server is created using this port number. No default value. |
| mlAppServicesPort | Port number for the MarkLogic AppServices app server. It is rare for this port to be changed, but if it is, this can be set to the correct port. Used for loading modules via XCC. Defaults to 8000. |
| mlRestAdminUsername | MarkLogic user for operations involving a client REST API, such as loading modules. If not set, mlUsername is used. No default value. |
| mlRestAdminPassword | Password for the user specified by mlRestAdminUsername. No default value. |
| mlContentForestsPerHost | When a content database is created, specifies the number of forests per host for it. Only applied when the database is created via the databases/content-database.json file. Defaults to 3. |
| mlDatabaseNamesAndReplicaCounts | Comma-delimited string of database names and forest replica counts. Useful for when you want to configure failover for a database and you don't need to specify any configuration for the forest replicas other than how many you want for each database. No default value. |
| mlDeleteForests | When a database is deleted via mlUndeploy, controls whether or not forests are deleted. If mlDeleteReplicas is set to true, this has no impact - currently, the forests and their replicas will be deleted together for efficiency reasons (far fewer calls to the Management API). Defaults to true. |
| mlDeleteReplicas | When a database is deleted via mlUndeploy, controls whether primary forests and their replicas are deleted first. Most of the time, you want this set to true as otherwise, the database can't be deleted. Defaults to true. |
| mlContentDatabaseName | When a REST API server is created, the content database name will default to "(mlAppName)-content". This property can be used to override that name. No default value. |
| mlModulesDatabaseName | When a REST API server is created, the modules database name will default to "(mlAppName)-modules". This property can be used to override that name. No default value. |

