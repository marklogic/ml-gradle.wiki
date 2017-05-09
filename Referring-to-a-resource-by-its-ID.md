In some cases, a resource - such as an app server - must refer to another resource - such as a certificate template - by its MarkLogic-generated ID instead of by the resource name. This creates a problem - what value do you put into the app server config file for the "ssl-certificate-template" field?

See how [ml-app-deployer supports this](https://github.com/marklogic-community/ml-app-deployer/wiki/Referring-to-a-resource-by-its-ID). 

The sample-project [includes an example of this too](https://github.com/marklogic-community/ml-gradle/blob/master/examples/sample-project/src/main/ml-config/servers/xdbc-server.xml). 