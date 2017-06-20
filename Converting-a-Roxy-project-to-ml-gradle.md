[Version 3.0 of ml-gradle](https://github.com/marklogic-community/ml-gradle/releases/tag/untagged-411ad059d24b3e41dc2b) will include support for migrating a Roxy project into a Gradle project. The current plan is to achieve this via a single Gradle task, followed by some zero or more manual steps that cannot be automated - e.g. 

    ./gradlew mlMigrateRoxyProject -Ppath=/path/to/roxy/project

Here's an overview of the steps that will the [tickets for Roxy migration](https://github.com/marklogic-community/ml-gradle/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3Aroxy%20) will cover:

1. Resources (e.g. databases, app servers, users) will be migrated by exporting them via the Manage API from an already-deployed Roxy application. This avoids trying to map the Roxy config file to Manage API payloads.
1. Roxy properties will be mapped to Gradle properties and copied into gradle.properties
1. ML module files will be copied from the Roxy project into the appropriate directories in the Gradle project
1. Custom Roxy tasks in app_specific.rb will be copied into build.gradle as custom Gradle tasks
1. Any manual steps that must be performed will be documented (e.g. when a user is exported, its password is not included, so the password will need to be added manually)

In addition, support is planned for running Roxy tests from Gradle, though this is a separate effort from migrating a Roxy project and may not be supported in the same release. 
