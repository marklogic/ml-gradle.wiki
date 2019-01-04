The MarkLogic [Data Hub Framework](https://marklogic.github.io/marklogic-data-hub/) (DHF) features a Gradle plugin that embeds a certain version of ml-gradle. If you'd like to force Gradle to use a specific version of ml-gradle while using DHF, you can use the below example in build.gradle as a starting point (in this example, DHF 4.1.0 is being forced to use ml-gradle 3.11.0):

```
buildscript {
    repositories {
        maven {
            url "https://plugins.gradle.org/m2/"
        }
    }
    dependencies {
        classpath "gradle.plugin.com.marklogic:ml-gradle:3.11.0"
        classpath "gradle.plugin.com.marklogic:ml-data-hub:4.1.0"
    }
}

plugins {
    id 'net.saliman.properties' version '1.4.6'
}

apply plugin: "com.marklogic.ml-data-hub"
```
