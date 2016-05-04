Writing a task that talks to the Management REST API on port 8002 is straightforward - you can write a custom task that references mlManageClient, which is an instance of [ManageClient](https://github.com/rjrudin/ml-app-deployer/blob/master/src/main/java/com/marklogic/mgmt/ManageClient.java):

    task example {
      doLast {
        mlManageClient.putJson("...")
      }
    }

Or you can extend MarkLogicTask and access the ManageClient that way as well:

    task example(type: com.marklogic.gradle.task.MarkLogicTask) {
      doLast {
        getManageClient().putJson("...")
      }
    }