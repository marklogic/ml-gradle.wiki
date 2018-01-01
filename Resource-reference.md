The sections below (ordered in the same fashion as the [Manage API docs](http://docs.marklogic.com/REST/management) provide information about each resource type that ml-gradle supports. 

Each section defines where resource payload files should be replaced, relative to a configuration directory. ml-gradle defaults to a single configuration directory of "src/main/ml-config".

Each resource is deployed via the Manage server on port 8002, unless otherwise noted. And the connection to port 8002 is made using the user specified by mlManageUsername, or mlUsername if mlManageUsername is not set, unless otherwise noted. 

## Alerting

- [API Docs](http://docs.marklogic.com/REST/management/alerting)
- Paths = ./alert, and ./databases/(name of database)/alert
- [Example project](https://github.com/marklogic-community/ml-gradle/tree/master/examples/alert-project), and an example of [database-specific alerting](https://github.com/marklogic-community/ml-app-deployer/tree/master/src/test/resources/sample-app/alert-config/databases)

## App servers

- [API Docs](http://docs.marklogic.com/REST/management/app-servers)
- Path = ./servers
- [Example files](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/servers)

## Clusters

- [API Docs](http://docs.marklogic.com/REST/management/clusters)
- Path = ./clusters
- [Example file](https://github.com/marklogic-community/ml-app-deployer/tree/master/src/test/resources/sample-app/cluster-test/clusters)

## CPF

- [API Docs](http://docs.marklogic.com/REST/management/content-processing-framework-(cpf))
- Path = ./cpf
- [Example project](https://github.com/marklogic-community/ml-gradle/tree/master/examples/cpf-project)

## Databases

- [API Docs](http://docs.marklogic.com/REST/management/databases)
- Path = ./databases
- [Example files](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/databases)
- [Properties](https://github.com/marklogic-community/ml-gradle/wiki/Property-reference#database-and-forest-properties)

If your application deploys a REST API server, ml-gradle will look for "./databases/content-database.json" as the content database to use for this REST API server. This allows for the database to be created with a certain number of forests before the call to /v1/rest-apis. 

## Flexible Replication

- [API Docs](http://docs.marklogic.com/REST/management/flexible-replication)
- Path = ./flexrep
- [Example project](https://github.com/marklogic-community/ml-gradle/tree/master/examples/flexrep-project)

## Forests

ml-gradle creates forests when it deploys a database. See [[Creating forests]] for the different ways that forests can be created.

- [API Docs](http://docs.marklogic.com/REST/management/forests)
- Path (for custom forests) = ./forests/(name of database)
- [Example project for custom forests](https://github.com/marklogic-community/ml-gradle/tree/master/examples/custom-forests-and-replicas-project)

## Groups

- [API Docs](http://docs.marklogic.com/REST/management/groups)
- Path = ./groups
- [Example file](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/groups)

## Mimetypes

- [API Docs](http://docs.marklogic.com/REST/management/mimetypes)
- Path = ./mimetypes
- [Example file](https://github.com/marklogic-community/ml-app-deployer/tree/master/src/test/resources/sample-app/src/main/ml-config/mimetypes)

## REST APIs

MarkLogic provides an endpoint for creating a REST server, a content database, and a modules database in a single call. The endpoints for these are listed under the "Client API" in the REST API docs, but they are invoked on port 8002 as part of the Manage API. Thus, they're treated as another resource type that ml-gradle can deploy and undeploy.

- [API Docs](http://docs.marklogic.com/REST/client/service-management)
- Path = ./rest-api.json . ml-gradle will look for this specific file when it calls the REST endpoint for creating a REST API server. 
- [Example file](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config)

## Scheduled Tasks

- [API Docs](http://docs.marklogic.com/REST/management/scheduled-tasks)
- Path = ./tasks
- [Example files](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/tasks)

## Security - Amps

- [API Docs](http://docs.marklogic.com/REST/management/security)
- Path = ./security/amps
- [Example file](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/security/amps)

## Security - Certificate Authorities

- [API Docs](http://docs.marklogic.com/REST/management/security)
- Path = ./security/certificate-authorities
- [Example file](https://github.com/marklogic-community/ml-app-deployer/tree/master/src/test/resources/sample-app/src/main/ml-config/security/certificate-authorities)

## Security - Certificate Templates

- [API Docs](http://docs.marklogic.com/REST/management/security)
- Path = ./security/certificate-templates
- [Example file](https://github.com/marklogic-community/ml-gradle/tree/master/examples/ssl-project/src/main/ml-config/security/certificate-templates)

## Security - External Security

This resource type is supported on ML8 but not yet ML9. 

- [API Docs](http://docs.marklogic.com/REST/management/security)
- Path = ./security/external-security
- [Example file](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/security/external-security)

## Security - Privileges

- [API Docs](http://docs.marklogic.com/REST/management/security)
- Path = ./security/privileges
- [Example file](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/security/privileges)

## Security - Protected Collections

TODO 

## Security - Protected Paths

TODO 

## Security - Query Rolesets

TODO

## Security - Roles

TODO

## Security - Users

TODO

## SQL Schemas and Views

TODO

## Temporal

TODO