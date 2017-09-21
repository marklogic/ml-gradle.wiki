ml-gradle wraps [ml-app-deployer](https://github.com/marklogic-community/ml-app-deployer) with a number of tasks, but in case you want to do something with the MarkLogic [Management API](http://docs.marklogic.com/REST/management) that isn't yet supported by ml-gradle, you can simply write a new Gradle task and use an instance of [ManageClient](https://github.com/marklogic-community/ml-app-deployer/blob/master/src/main/java/com/marklogic/mgmt/ManageClient.java) to easily invoke Management API endpoints. The ManageClient wraps an instance of Spring's RestTemplate and is already configured with the connection properties in your gradle.properties file.

The [sample-project Gradle file](https://github.com/marklogic-community/ml-gradle/blob/master/examples/sample-project/build.gradle) shows an example of how to do this, and an example is shown below as well. This simple example invokes a database endpoint for merging a database, and it utilizes the "postJson" convenience method on ManageClient along with configuration data found in the [AppConfig](https://github.com/marklogic-community/ml-app-deployer/blob/master/src/main/java/com/marklogic/appdeployer/AppConfig.java) instance returned by "getAppConfig".

    task mergeContentDatabase(type: com.marklogic.gradle.task.MarkLogicTask) {
        doLast {
            getManageClient().postJson("/manage/v2/databases/" + getAppConfig().getContentDatabaseName(), '{"operation":"merge-database"}')
        }
    }

If you need to talk to the REST API port associated with your application, you can extend MarkLogicTask and get an instance of a MarkLogic DatabaseClient:

    task example(type: com.marklogic.gradle.task.MarkLogicTask) {
      doLast {
        def client = newClient()
        // Do something with the client - see http://docs.marklogic.com/javadoc/client/index.html
      }
    }

You can also write a task with custom XQuery code (and perhaps SJS code - it's sent over XCC, I haven't tried SJS yet) by extending XccTask:

    task myTask(type: com.marklogic.gradle.task.XccTask) {
      xccUrl = "my XCC connection URL here"
      xquery = "my XQuery code here"
    }

You can use Gradle variables to populate xccUrl - e.g. "${mlUsername}:${mlPassword}@${mlHost}:8000/some-database". 