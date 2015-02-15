You can easily create - i.e. stub out - a new REST API resource (or "service") via the following command:

    gradle mlCreateResource -PresourceName=sample

The resourceName project property is required; it is used to name the resource file and its namespace. The following files will be created in your project:

1. src/main/xqy/services/sample.xqy
1. src/main/xqy/services/metadata/sample.xml

The metadata file is used to provide metadata to the REST API when your resource is installed. You can customize this as you wish. 