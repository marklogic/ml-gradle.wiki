The [management REST API in ML8](http://docs.marklogic.com/REST/management/content-processing-framework-(cpf)) provides endpoints for managing the building blocks of CPF - pipelines, domains, and CPF configurations. The sample-project in this repository includes [examples of these config files](https://github.com/marklogic-community/ml-gradle/tree/master/examples/sample-project/src/main/ml-config/cpf). 

You can also easily load all of the default CPF pipelines as part of your deployment process, as the management API provides [an operation for this](http://docs.marklogic.com/REST/POST/manage/v2/databases/[id-or-name]/pipelines). See the [sample-project build file](https://github.com/marklogic-community/ml-gradle/blob/master/examples/sample-project/build.gradle) for an example of how to add this command to your deployment. 

### Pipeline issue

As of ML 8.0-3, if you update a pipeline via the management REST API - and that will happen if you run mlDeploy twice in a row, or mlDeploy followed by mlDeployCpf - the state-transition elements/fields are dropped from the pipeline definition. The easiest workaround for this is to run:

    gradle mlRedeployCpf

This will first clear the triggers database and then deploy the CPF resources. Note that this will delete any custom triggers that you're loading (which currently must be done via custom Gradle tasks - I think support for triggers in the management REST API is due in some release of ML8), so you'll most likely want to run your tasks for creating custom triggers again. 