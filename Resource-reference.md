The sections below (ordered in the same fashion as the [Manage API docs](http://docs.marklogic.com/REST/management) provide information about each resource type that ml-gradle supports. 

Each section defines where resource payload files should be replaced, relative to a configuration directory. ml-gradle defaults to a single configuration directory of "src/main/ml-config".

Each resource is deployed via the Manage server on port 8002, unless otherwise noted. And the connection to port 8002 is made using the user specified by mlManageUsername, or mlUsername if mlManageUsername is not set, unless otherwise noted. 

## Alerting

- [Endpoints](http://docs.marklogic.com/REST/management/alerting)
- Paths = ./alert, and ./databases/(name of database)/alert
- [Example project](https://github.com/marklogic-community/ml-gradle/tree/master/examples/alert-project), and an example of [database-specific alerting](https://github.com/marklogic-community/ml-app-deployer/tree/master/src/test/resources/sample-app/alert-config/databases)

## App servers

- [Endpoints](http://docs.marklogic.com/REST/management/app-servers)
- Paths = ./servers
- [Example files](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/servers)

## Clusters

- [Endpoints](http://docs.marklogic.com/REST/management/clusters)
- Paths = ./clusters
- [Example file](https://github.com/marklogic-community/ml-app-deployer/tree/master/src/test/resources/sample-app/cluster-test/clusters)

## CPF

- Path = ./cpf
- [Example project](https://github.com/marklogic-community/ml-gradle/tree/master/examples/cpf-project)

## Databases

- [Manage endpoints](http://docs.marklogic.com/REST/management/databases)
- Path = ./databases
- [Examples](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/databases)
- [Properties](https://github.com/marklogic-community/ml-gradle/wiki/Property-reference#database-and-forest-properties)

If your application deploys a REST API server, ml-gradle will look for "./databases/content-database.json" as the content database to use for this REST API server. This allows for the database to be created with a certain number of forests before the call to /v1/rest-apis. 

## Flexible Replication

TODO 

## Forests

TODO 

## Groups

TODO

## Mimetypes

TODO

## REST APIs

TODO

## Scheduled Tasks

TODO

## Security - Amps

TODO

## Security - Certificate Authorities

TODO 

## Security - Certificate Templates

TODO

## Security - External Security

TODO

## Security - Privileges

TODO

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