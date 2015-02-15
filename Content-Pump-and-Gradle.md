The MlcpTask class allows you to invoke [mlcp](http://docs.marklogic.com/guide/ingestion/content-pump#chapter) via a Gradle task.

The main benefit of using MlcpTask vs JavaExec is that MlcpTask will pull host/xdbcPort/username/password properties from the instance of mlAppConfig in your project. Another benefit is you don't need to download mlcp and put the executable in your path - you can run this from anywhere, as all of mlcp's libraries are downloaded via Gradle. That's also handy for something like running mlcp on a Jenkins CI server. 

MlcpTask also provides task properties for a subset of mlcp's command-line arguments. These are just syntactic sugar - since MlcpTask extends JavaExec, you can always pass properties through JavaExec's "args" property.

One thing to note with using mlcp - as of the 1.2-3 version of mlcp-Hadoop2, mlcp requires version 1.4.01 of xml-apis, but its dependency on commons-modeler forces version 2.0.2 of xml-apis to be used instead. This breaks mlcp. To fix this, you have be a little creative in how you express a dependency on mlcp. Here's how I handle it, via an "mlcp" configuration:

    dependencies {
      // Gotta make commons-modeler non-transitive so it doesn't import xml-apis 2.0.2, which breaks mlcp
      mlcp('com.marklogic:mlcp-Hadoop2:1.2-3') {
        exclude module:"commons-modeler"
      }
      mlcp('commons-modeler:commons-modeler:2.0') {
        transitive = false`
      }
    }

    task sample(type: com.marklogic.gradle.task.MlcpTask) {
      classpath = configurations.mlcp
      command = "IMPORT"
      input_file_path = "my-input-file.txt"
      input_file_type = "delimited_text"
      output_collections = "my-collection"
      etc...
    }

