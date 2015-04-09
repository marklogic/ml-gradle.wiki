The [CreateTriggersTask](https://github.com/rjrudin/ml-gradle/blob/master/src/main/groovy/com/marklogic/gradle/task/trigger/CreateTriggersTask.groovy) (which is mistakenly named "CreateTriggers" instead of "CreateTrigger") allows you to create a trigger in your application's triggers database. The task assumes a number of defaults for the various inputs for creating a trigger. 

An example is shown below:

    task createMyTrigger(type: com.marklogic.gradle.task.trigger.CreateTriggersTask) {
      xccUrl = appConfig.xccUrl
      triggerName = "my-trigger"
      description = "This is an example of creating a trigger"
      dataEventCommit = "post"
      dataEventScopeArgs = ["some-collection"]
      dataEventContentArgs = ["create", "modify", "delete"]
      moduleRoot = "/"
      modulePath = "/ext/sample-app/triggers/my-trigger.xqy"
    }
