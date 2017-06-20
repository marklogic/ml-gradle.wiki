The main challenge with providing this support has less to do with Gradle or ml-gradle and more to do with converting the Roxy XML configuration file into a set of Manage API-compliant payloads, along with whether the Roxy XML file is converted into XML or JSON. This should largely be a straightforward mapping, but there could likely be some unexpected gotchas with particular resources. And of course there are many MarkLogic resources to cover as well.

To see the tickets for Roxy support, just go to https://github.com/marklogic-community/ml-gradle/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3Aroxy%20

Overall plan:

1. Need to migrate resources (this will involve exporting them from an already-deployed Roxy app)
1. Need to map/copy Roxy properties into Gradle properties
1. Need to copy ML module files into expected locations in Gradle project
1. Need to copy/migrate custom Roxy tasks into custom Gradle tasks
1. Need to document what's not automated and/or what must be addressed manually
1. (Optional) Provide support for running Roxy tests (this is really a separate effort that doesn't have much to do with Gradle)


Ultimate goal:

1. ./gradlew mlCopyRoxyProject -Ppath=/path/to/gradle/project
1. Then do zero or more manual steps

