The [4.5.0 release of ml-gradle](https://github.com/marklogic-community/ml-gradle/releases/tag/4.5.0) provides support for connecting to Progress Data Cloud (formerly called "MarkLogic Cloud", and also referred to as "PDC"). This guide provides details on deploying your ml-gradle-based application to PDC.  

## Getting started

To demonstrate this support, let's first start with the simplest set of configuration properties for connecting to PDC:

    mlHost=example.beta.marklogic.cloud
    mlAuthentication=cloud
    mlCloudApiKey=changeme
    mlCloudBasePath=/ml/ml12/default
    mlForestDataDirectory=/usr/data/

An explanation of each property follows:

- `mlHost` is always needed to tell ml-gradle which host to connect to.
- `mlAuthentication` tells ml-gradle to use the given authentication strategy for every connection it makes. This is useful for PDC because it's not possible to use any other strategy besides "cloud".
- `mlCloudApiKey` defines the PDC API key for authenticating with PDC. This API key is unique to a user and is used in place of credentials such as a username and password. See the [PDC documentation on API keys](https://docs.progress.com/bundle/progress-data-cloud-use/page/topics/account-settings/manage-api-key.html) for information on generating a key.
- `mlCloudBasePath` defines the common path for the base path that maps to each MarkLogic app server. 
- `mlForestDataDirectory=/usr/data/` is required per the [PDC documentation on ml-gradle usage](https://docs.progress.com/bundle/progress-data-cloud-use/page/topics/access-your-services/marklogic/ml-gradle-integration.html).

Depending on how MarkLogic is configured in your PDC tenancy, you may also need to set the `mlGroupName` property in case the sole group in your MarkLogic cluster does not have the default name of "Default". For example, if your MarkLogic cluster contains a single group named `mls`, you will need to include the following property:

    mlGroupName=mls

### Creating a REST API app server 

If you wish to create one or more REST API app servers as part of the application you deploy to MarkLogic in PDC, you will need to configure two properties for each server so that you can authenticate with each server. 

To do so, add a file per server to `src/main/ml-config/servers` - the name of the file does not matter. For sake of example, we'll use "my-server.json". In that file, add the following:

```
{
  "server-name": "name of your REST API app server",
  "authentication": "saml",
  "external-security": [ "ML_CLOUD_TOKEN" ]
}
```

After running `mlDeploy`, your REST API app server(s) will now support SAML-based authentication as required by PDC. 

### Configuring base paths

In PDC, all connections are made via HTTPS over port 443. Because a client cannot connect directly to a MarkLogic app server via its port, PDC defines a set of "integration endpoints" that map to each MarkLogic app server. Users will also be able to define their own integration endpoints that map to ports of app servers that they create. In ml-gradle, a base path is configured that references an integration endpoint in order to connect to an app server (the term "base path" is used because this functionality is not specific to PDC). 

When a PDC instance is provisioned, a set of base paths will already be defined for the MarkLogic Manage, Admin, and App-Services app servers. These base paths will all have a common domain to them - for example:

- Manage server = `/ml/ml12/default/manage`
- Admin server = `/ml/ml12/default/admin`
- App-Services server = `/ml/ml12/default/app-services`

A user can then define e.g. `mlCloudBasePath=/ml/ml12/default`, and ml-gradle will use this to construct base paths based on the above naming convention. If a user has adjusted their base paths, they may instead define `mlManageBasePath`, `mlAdminBasePath`, and `mlAppServicesBasePath` so that ml-gradle knows what path to use when connecting to each of these app servers. 

If you have then configured an integration endpoint in PDC for a REST API app server with a value of `/ml/ml12/default/my-server`, you can then set the following property:

    mlRestBasePath=/my-server

Please see the [PDC documentation](https://docs.progress.com/bundle/progress-data-cloud-use/page/topics/access-your-services/marklogic/expose-an-app-server.html) for more information on integration endpoints. 

### Creating integration endpoints

As noted in the section above, in order to access a MarkLogic app server in PDC, an "integration endpoint" must be created in PDC that maps a base path to the app server. Starting in ml-gradle 6.2.0, you can now create these while deploying an application. 

Integration endpoints are defined as JSON files in your project in the following location:

    src/main/pdc-config/service/mlendpoints/(MarkLogic service DNS name)/(any filename).json

The "DNS name" for a MarkLogic service is required so that you can deploy integration endpoints for multiple MarkLogic services in your PDC tenancy. The DNS name can be found in the PDC UI by clicking on "Edit Service" for a MarkLogic service; the "Cluster DNS Name" is the value to use. 

Each JSON file then defines an integration endpoint with the following fields:

```
{
  "name": "myServer",
  "displayName": "myServer",
  "port": 8006,
  "supportedByCloud": true,
  "path": "somepath/"
}
```

The `name` and `port` must match that of a MarkLogic app server. You choose the value of `path`. If you were to configure this via the PDC UI, `path` corresponds to the "Endpoint" field in the form in the PDC UI for manually creating an integration an endpoint. You can find more information about the above payload in your PDC tenancy by clicking on the question mark icon in the PDC user interface and selecting "Management API", clicking on "Service", and then scrolling to the "PUT /api/service/mlendpoints/{id}/http" endpoint definition. 

When you run `mlDeploy`, the endpoint files you've defined will be sent to your PDC tenancy. Note that any existing MarkLogic integration endpoints for each MarkLogic DNS name will be replaced by the set of endpoints you've configured. 

### Connecting via HTTPS

All connections to PDC require HTTPS. Depending on the Java Virtual Machine (JVM) that you are using with ml-gradle, you may need to add the certificate associated with your PDC instance to the truststore of your JVM. This will be apparent if you try to connect to PDC and receive an error like this:

    Unable to call token endpoint at https://example.beta.marklogic.cloud/token; cause: PKIX path building failed

The error message of "PKIX path building failed" means that the JVM was not able to trust the certificate associated with your PDC instance, resulting in the connection failing. 

Numerous articles exist on the Internet with instructions for obtaining a public certificate and adding it to your JVM's truststore; [this article](https://medium.com/expedia-group-tech/how-to-import-public-certificates-into-javas-truststore-from-a-browser-a35e49a806dc) provides fairly clear instructions.

A tip while doing this - if your computer has multiple JVMs installed, it is easy to accidentally import the certificate into the truststore of a JVM other than the one you're using. Be sure that the "JAVA_HOME" environment variable points to the same JVM installation in the terminal window where you use `keytool` to import the certificate and the terminal window where you run ml-gradle. 

### Loading REST extensions

The `mlRestPort` property provides a convenience for easily creating a new REST API server in MarkLogic, which includes a content database and a modules database. ml-gradle has always used this property for two purposes - defining the port for this new app server, and also when loading REST extensions, which MarkLogic requires be loaded via the app server from which they will be used. 

When deploying an application to PDC, `mlRestPort` can still be used for creating a new REST API server, but it cannot be used for loading REST extensions. A base path must be used instead, as the port is not directly accessible. To support this, a user defines the `mlRestBasePath` property based on the integration endpoint that they have configured in PDC - for example:

    mlCloudBasePath=/marklogic/test
    mlRestBasePath=/my-server

This will result in REST extensions being loaded via the above path - for example, a REST transform will be loaded via `/marklogic/test/my-server/v1/config/transforms`. 

For any documents that are not REST extensions - such as data, schemas, and modules that are not REST extensions - ml-gradle will continue to default to using the App-Services app server. As noted above, the path for this is either defined via `mlCloudBasePath` plus "/app-services", or via `mlAppServicesBasePath`. 

If you do not specify `mlCloudBasePath`, then `mlRestBasePath` should include the full path - e.g. 

    mlRestBasePath=/marklogic/test/my-server
