ml-gradle provides a simple, Maven-repository-based mechanism for depending on external packages of reusable MarkLogic modules. This allows you to reuse modules without adding them to your own version control system, thus treating them as true thirdparty dependencies. 

This mechanism works for any module too - JavaScript, XQuery, REST extensions - anything you would normally load into a modules database can be loaded via this mechanism as well. 

As an example of how to use this, we'll refer to the the [ml-unit-test modules package](https://github.com/marklogic-community/ml-unit-test/blob/master/marklogic-unit-test-modules/build.gradle). That Gradle file is also an example of how to create a package of reusable modules that can be published to any Maven repository and then depended on via the mechanism described below. 

## Declaring a dependency on an external package

In our example, we'll have a project (such as the [unit testing example project](https://github.com/marklogic-community/ml-gradle/tree/master/examples/unit-test-project)) that wants to reuse the ml-unit-test package of modules. With ml-gradle, all we need to do is add this to our build.gradle file:

    repositories { jcenter() } // you may already have this in your Gradle file
    
    dependencies { // If you already have a dependencies block, just add the line below to it
      mlRestApi "com.marklogic:marklogic-unit-test-modules:0.12.0"
    }

That "mlRestApi" configuration is created when the ml-gradle plugin is applied. It allows you to register zero to many dependencies on external packages of MarkLogic modules, such as ml-unit-test-modules. 

The ml-gradle "mlPrepareRestApiDependencies" task will then look for mlRestApi dependencies. For each one that it finds, it unzips the package (which Gradle downloads for us automatically) to "build/mlRestApi/(name of module)" (assuming "build" as the default Gradle build directory). Thus, if you were to run this task with the above dependency, you'll now have a "build/mlRestApi/ml-unit-test-modules/ml-modules" directory containing all of the ml-unit-test modules. 

## Loading external modules 

Now that we have a dependency on an external package, we want to load those modules into our modules database, in addition to our own application modules (we'll assume those are under the default directory of src/main/ml-modules). 

It's rare that you'll run the aforementioned "mlPrepareRestApiDependencies" task directly though. It's run automatically via mlDeploy, mlLoadModules, and mlReloadModules. Note that mlWatch does not depend on it - but see below for how to integrate external packages with mlWatch.

Thus, if we do a simple deployment using our example:

    gradle mlDeploy

Then ml-gradle will load all of the ml-unit-test modules into the application's modules database.

The reason that these modules are loaded is because when mlPrepareRestApiDependencies runs, it adds each "build/mlRestApi/(name of package)/ml-modules" directory to the list of module paths that modules are loaded from. In addition, ml-gradle will load modules from these directories first, so that if your application modules - specifically REST API modules like services - import these library modules in these directory, those import statements will succeed. 

## Integrating with mlWatch

The mlWatch task is very handy for automatically loading your application modules as you develop. Sometimes though, you may want to modify the code in an external package to see what effect it'll have - perhaps in preparation for submitting a pull request to the owner of the package of modules. 

There are two ways to make mlWatch load the external modules. First, we can make mlWatch depend on mlPrepareRestApiDependencies so that the list of module paths that mlWatch reads from includes those under "build/mlRestApi/":

    mlWatch.dependsOn mlPrepareRestApiDependencies

Note if you take this approach, ml-gradle will overwrite any changes you've made already to files under "build/mlRestApi" by unzipping each external package again.

Alternatively, you can modify mlModulePaths to explicitly add each directory - be sure to include your own application modules!

    mlModulePaths=build/mlRestApi/ml-unit-test-modules/ml-modules,src/main/ml-modules

This approach is useful to ensure that ml-gradle doesn't overwrite any changes you've made under build/mlRestApi, as the mlPrepareRestApiDependencies task won't be run. 

## Why the name mlRestApi?

This name was chosen because the modules are loaded via a MarkLogic REST API instance - whether it's the out-of-the-box REST API server on port 8000, or - in the case of REST API extensions - your own REST API instance. 

In hindsight, something like "mlModules" or "mlExternalModules" may have been better. A future release may support a name like this, with mlRestApi being deprecated but still supported. 

