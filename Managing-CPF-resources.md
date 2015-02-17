ml-gradle provides [several tasks](https://github.com/rjrudin/marklogic-java/tree/master/ml-gradle/src/main/groovy/com/marklogic/gradle/task/cpf) for managing CPF resources. These tasks allow you to perform the steps necessary for utilizing CPF:

1. Creating a domain
1. Creating a domain configuration
1. Inserting a pipeline

Let's first look at setting up CPF to support MarkLogic Alerting. We first need to [create a domain](http://docs.marklogic.com/dom:create) for documents that may generate alerts. Let's do that for the "sample" collection:

    task createRevisionDomain(type: com.marklogic.gradle.task.cpf.CreateDomainTask) {
      domainName = "sample"
      domainDescription = "The sample collection"
      scope = "collection"
      scopeUri = "revision"
    }

Next, we need to [create a domain configuration](http://docs.marklogic.com/dom:configuration-create). We'll use our sample domain as the default domain:

    task createRevisionDomainConfiguration(type: com.marklogic.gradle.task.cpf.CreateDomainConfigurationTask) {
      restartUser = mlAppConfig.username
      defaultDomainName = "sample"
    }

Note that in this case, we reuse the username defined in mlAppConfig. You can of course customize this to be any MarkLogic username. Also, this task sets a couple default properties. It assumes that the evaluation context is a modules database named after the mlAppConfig.name property - e.g. if the name of your application is "myapp", then it assumes the modules database is "myapp-modules". It also sets default permissions of app-user:read and app-user:execute. 

MarkLogic Alerting requires the Status Change Handling and Alerting pipelines, so we'll handle those next. ml-gradle has a special task - InsertSystemPipelineTask - for inserting system pipelines - i.e. pipelines included in MarkLogic. And because it's common to need to insert these two pipelines, ml-gradle has a task for each, and each is registered by ml-gradle under the names "mlInsertSchPipeline" and "mlInsertAlertingPipeline". So in this case, we don't need to create any new tasks. We can just call these tasks via Gradle or, more likely, attach them to another task via the Gradle dependsOn parameter. 

Let's say we instead want to insert our own pipeline. To do, we'll use InsertPipelinesTask, which expects to read pipeline XML files from the file system. Typically, you'll put a pipeline in your project directory. There's no required location, but let's say we have a "my-pipeline.xml" file under "src/main/xqy/cpf". Here's how we'd insert this pipeline:

    task insertMyPipeline(type: com.marklogic.gradle.task.cpf.InsertPipelinesTask) {
      filePaths = ["src/main/xqy/cpf/my-pipeline.xml"]
      domainNames = ["sample"]
    }

Note that we can specify multiple file paths and multiple domain names. Each pipeline will be attached to each domain. If you do not want this behavior, just create multiple instances of this task class. 

To clean up CPF resources, ml-gradle currently just supports removing domains via RemoveDomainsTask:

    task removeDomain(type: com.marklogic.gradle.task.cpf.RemoveDomainsTask) {
      domainNames = ["sample"]
    }

ml-gradle will soon support removing all CPF resources - domains, domain configurations, and pipelines. 

## PDF Conversion Example

    //----------------------------------------
    // CPF Setup
    
    task mlInsertSystemPipelines(dependsOn: ["mlInsertSchPipeline"], group: "CPF")
    
    task createPdfDomain(type: com.marklogic.gradle.task.cpf.CreateDomainTask, group: "CPF") {
      domainName = "pdf-domain"
      domainDescription = "PDF processing"
      scope = "collection"
      scopeUri = "pdf"
      pipelineNames = ["Status Change Handling", "PDF Conversion (Paged Text, No Rendering)"]
    }
    
    task createPdfDomainConfiguration(type: com.marklogic.gradle.task.cpf.CreateDomainConfigurationTask) {
    	restartUser = mlAppConfig.username
    	defaultDomainName = "pdf-domain"
    }
    
    task insertPdfPipeline(type: com.marklogic.gradle.task.cpf.InsertSystemPipelineTask) {
    	filename = "Installer/conversion/alternatives/paged-text-pdf-pipeline.xml"
    }
    
    task removeDomain(type: com.marklogic.gradle.task.cpf.RemoveDomainsTask) {
    	domainNames = ["pdf-domain"]
    }
    
    task installCpfResources(dependsOn: ["mlInsertSystemPipelines", "createPdfDomain", "createPdfDomainConfiguration", "insertPdfPipeline"], group: "CPF")
    createPdfDomainConfiguration.mustRunAfter createPdfDomain
    createPdfDomain.mustRunAfter mlInsertSystemPipelines
    createPdfDomain.mustRunAfter insertPdfPipeline 