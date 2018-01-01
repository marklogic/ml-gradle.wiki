For understanding and using ml-gradle, you'll most likely want to visit the following pages:

- [[Getting started]]
- [[Property reference]] - list of all properties supported by ml-gradle
- [[Resource reference]] - list of all resources supported by ml-gradle

In addition, please see the FAQ below and all the other pages in the index on the right.

## Frequently Asked Questions

**Where should I start to learn ml-gradle?**

Start with the [[Getting Started guide|Getting-started]] mentioned above. 

**But how does ml-gradle really work?**

See [[How ml-gradle works|How-ml-gradle-works]].

**I'm using Roxy; how would I start using ml-gradle?**

See [[Migrating a Roxy project to ml gradle|Migrating a Roxy project to ml gradle]]

**What are all the different ways to configure ml-gradle?**

See [[Configuring ml-gradle|Configuring-ml-gradle]].

**What are all the properties that ml-gradle looks for?**

See [[the Property Reference|Property-reference]].

**How do I override properties for local development or some other environment?**

See [this project](../tree/master/examples/properties-project) for an example of using the Gradle properties plugin for customizing properties for local development and any other environment. 

**How are the tokens set in configuration files?**

The mlAppConfig.customTokens property in a build.gradle file translates to the customTokens Map on an instance of [AppConfig](../../../ml-app-deployer/blob/master/src/main/java/com/marklogic/appdeployer/AppConfig.java) in ml-app-deployer. For more information, see the [ml-app-deployer Wiki page](../../../ml-app-deployer/wiki/Commands-and-tokens).

**How do I add a new resource or transform?**

See [[Creating a new resource|Common-tasks#create-a-new-resource]] and [[Creating a new transform|Common-tasks#create-a-new-transform]].

**How do I add a new set of search options?**

You can put a search options file at `src/main/ml-modules/options`, and when you run "mlLoadModules", ml-gradle will automatically load each XML/JSON file in that directory. Each options file will then be available at /v1/config/query/(name of options file minus extension), as defined in [the Client REST API docs](http://docs.marklogic.com/REST/GET/v1/config/query/['default'-or-name]). See the [Search API docs](http://docs.marklogic.com/guide/search-dev/query-options) for instructions on how to create a search options file. 

**How do I perform a deployment in an environment that doesn't have access to my dependency repositories?**

The [disconnected-project build file](../../blob/master/examples/disconnected-project/build.gradle) shows a non-ml-gradle-specific way of creating a package that can be used for offline/disconnected deployments that don't depend on any repositories. 

**Do the names of configuration files matter?**

They only matter for ordering purposes when ml-gradle processes each file in a directory. And so far, that only matters for roles - since a role can depend on another role, it's important that you can use the file name to control the order in which each file is processed (and the order is alphabetic). Otherwise, the name of the file has no bearing at all on what's actually sent to the management REST API - the contents of the file are what's read in and sent in the request. 

**How do I extend ml-gradle?**

The easiest way to extend what ml-gradle can do is by [[writing your own commands|Writing-your-own-command]] and [[writing your own tasks|Writing-your-own-management-task]].