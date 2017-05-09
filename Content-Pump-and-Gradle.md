The MlcpTask class allows you to invoke [mlcp](http://docs.marklogic.com/guide/ingestion/content-pump#chapter) via a Gradle task.

The main benefit of using MlcpTask vs JavaExec is that MlcpTask will use the mlHost/mlRestAdminUsername/mlRestAdminPassword properties by default, which are defined in the mlAppConfig instance that ml-gradle instantiates in Gradle. Another benefit is you don't need to download mlcp and put the executable in your path - you can run this from anywhere, as all of mlcp's libraries are downloaded via Gradle. That's also handy for something like running mlcp on a Jenkins CI server. 

MlcpTask also provides task properties for a subset of mlcp's command-line arguments. These are just syntactic sugar - since MlcpTask extends JavaExec, you can always pass properties through JavaExec's "args" property.

Below is an example of using MlcpTask and pulling in the mlcp dependencies (this omits the configuration needed for pulling in ml-gradle - see [the sample-project build file](https://github.com/marklogic-community/ml-gradle/blob/master/examples/sample-project/build.gradle) for a more complete example, which shows both import and export tasks):

    configurations {
      mlcp
    }

    dependencies {
      mlcp "com.marklogic:mlcp-Hadoop2:1.3-2"
      mlcp "com.marklogic:marklogic-mapreduce2:2.1.2"
    }

    task sample(type: com.marklogic.gradle.task.MlcpTask) {
      classpath = configurations.mlcp
      command = "IMPORT"
      input_file_path = "my-input-file.txt"
      input_file_type = "delimited_text"
      output_collections = "my-collection"
      // Can also override the default properties
      // username = "some-other-username"
      etc...
    }

## Content Pump and Transform
Be aware that MlcpTask will default to port 8000 but run against your database.  IF you specify a transform parameter in your MlcpTask, then you will need to override this port to your XDBC server or xdbc-enabled REST server in your build.gradle file. 

## Writing log output to MarkLogic
New in ml-gradle 2.6.0 - you can set the logOutputUri parameter to define a URI for mlcp log output to be written to:

    task sample(type: com.marklogic.gradle.task.MlcpTask) {
      ...
      logOutputUri = "/mlcp-output.txt"
    }

