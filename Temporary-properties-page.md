Table example


| Property  | Description |
| --- | --- |
| mlUsername | The default MarkLogic username for any call to MarkLogic |
| mlPassword | The default MarkLogic password for any call to MarkLogic |
| mlAppName | Application name that is used as a prefix for creating a variety of resources, such as a REST API server and a content database|
| mlConfigDir | Deprecated, use mlConfigPath |
| mlConfigPath | Path to the parent directory containing all of the configuration directories. Defaults to src/main/ml-config. |
| mlSchemasPath | Path to files that should be loaded into the application's schemas database. |
| mlHost | The MarkLogic host that requests should be sent to; defaults to localhost |
| mlNoRestServer | Set this to true so that mlDeploy will not create a REST API server by default |
| mlRestPort | If a REST API server is created by default (will be unless mlNoRestServer is set to true), this port number is used for it |
| mlTestRestPort | If set to above zero, a test REST API server is created using this port number |
| mlAppServicesPort | Port number for the MarkLogic AppServices app server; defaults to 8000. It is rare for this port to be changed, but if it is, this can be set to the correct port. Used for loading modules via XCC. |
| mlRestAdminUsername | MarkLogic user for operations involving a client REST API, such as loading modules. If not set, mlUsername is used. |
| mlRestAdminPassword | Password for the user specified by mlRestAdminUsername. |
| mlContentForestsPerHost | When a content database is created, specifies the number of forests per host for it. Only applied when the database is created via the databases/content-database.json file. |
| mlDatabaseNamesAndReplicaCounts | Comma-delimited string of database names and forest replica counts. Useful for when you want to configure failover for a database and you don't need to specify any configuration for the forest replicas other than how many you want for each database. |
