[Corb](https://developer.marklogic.com/code/corb) is a very useful tool for transforming a large number of documents in your MarkLogic database. And since corb depends on a couple jars and some configuration parameters that ml-gradle most likely already knows about, the task CorbTask was created to make it easy to run corb. Below is a basic approach for setting up your Gradle file to use CorbTask.

First, we need to pull in the Corb and XCC jars. The Corb jar currently is not available from the MarkLogic Maven repository, so I've added it to the one that I maintain. So we'll setup our repositories first:

    repositories {
      maven {url "http://developer.marklogic.com/maven2/"}
      maven {url "http://rjrudin.github.io/marklogic-java/releases"}
    }

And then we'll add a "corb" configuration and a couple dependencies for it:

    configurations { corb }
    dependencies {
      corb "com.marklogic:corb:1.0"
      corb "com.marklogic:marklogic-xcc:7.0.4"
    }

You may not need a separate configuration - for example, if you're using the Gradle java plugin, and you already have XCC on your compile/runtime classpath, you could skip the "corb" configuration and just add a "runtime 'com.marklogic:corb:1.0'" dependency. 

