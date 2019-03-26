ml-gradle provides a simple, Maven-repository-based mechanism for depending on external bundles of files for MarkLogic, where those files can be modules, data, system plugins, schemas, or anything else a bundle provider wants to include. This allows you to reuse MarkLogic assets without adding them to your own version control system, thus treating them as true thirdparty dependencies. 

For modules in particular, this mechanism works for any module too - JavaScript, XQuery, REST extensions - anything you would normally load into a modules database can be loaded via this mechanism as well. 

As an example of how to use this, this page refers to the the [ml-unit-test modules package](https://github.com/marklogic-community/ml-unit-test/blob/master/marklogic-unit-test-modules/build.gradle). That Gradle file is also an example of how to create a package of reusable modules that can be published to any Maven repository and then depended on via the mechanism described below. 

For a complete example that depends on a bundle including all kinds of supported files, please see [this example project](https://github.com/marklogic-community/ml-gradle/tree/dev/examples/dependency-project).

## Important note!

Prior to 3.13.0, the name of the configuration used for bundles was "mlRestApi". This is now named "mlBundle". "mlRestApi" is deprecated but still supported; both configurations are processed by the same ml-gradle task and are identical in function. 

## Declaring a dependency on a bundle

In our example, we'll have a project (such as the [unit testing example project](https://github.com/marklogic-community/ml-gradle/tree/master/examples/unit-test-project)) that wants to reuse the ml-unit-test package of modules. With ml-gradle, all we need to do is add this to our build.gradle file:

    repositories { jcenter() } // you may already have this in your Gradle file
    
    dependencies { // If you already have a dependencies block, just add the line below to it
      mlBundle "com.marklogic:marklogic-unit-test-modules:0.12.0"
    }

That "mlBundle" configuration is created when the ml-gradle plugin is applied. It allows you to register any number of dependencies on bundles, such as ml-unit-test-modules. 

The ml-gradle "mlPrepareBundles" task will then look for mlBundle dependencies. For each one that it finds, it extracts the expected zip file (which Gradle downloads for us automatically) to "build/mlBundle/(name of bundle)" (assuming "build" as the default Gradle build directory). Thus, if you were to run this task with the above dependency, you'll now have a "build/mlBundle/ml-unit-test-modules/ml-modules" directory containing all of the ml-unit-test modules. 

## Loading modules from bundles

Now that we have a dependency on a bundle, we want to load the modules from that bundle into our modules database, in addition to our own application modules (we'll assume those are under the default directory of src/main/ml-modules). 

It's rare that you'll run the aforementioned "mlPrepareBundles" task directly though. It's run automatically via mlDeploy, mlLoadModules, and mlReloadModules. Note that mlWatch does not depend on it - but see below for how to integrate bundles with mlWatch.

Thus, if we do a simple deployment using our example:

    gradle mlDeploy

Then ml-gradle will load all of the ml-unit-test modules into the application's modules database.

The reason that these modules are loaded is because when mlPrepareRestApiDependencies runs, it adds each "build/mlRestApi/(name of package)/ml-modules" directory to the list of module paths that modules are loaded from. In addition, ml-gradle will load modules from these directories first, so that if your application modules - specifically REST API modules like services - import these library modules in these directory, those import statements will succeed. 

## Integrating with mlWatch

The mlWatch task is very handy for automatically loading your application modules as you develop. Sometimes though, you may want to modify the code in a bundle to see what effect it'll have - perhaps in preparation for submitting a pull request to the owner of the bundle. 

There are two ways to make mlWatch load modules from bundles. First, we can make mlWatch depend on mlPrepareBundles so that the list of module paths that mlWatch reads from includes those under "build/mlBundle/":

    mlWatch.dependsOn mlPrepareBundles

Note if you take this approach, ml-gradle will overwrite any changes you've made already to files under "build/mlBundle" by extracting each bundle again.

Alternatively, you can modify mlModulePaths to explicitly add each directory - be sure to include your own application modules!

    mlModulePaths=build/mlBundle/ml-unit-test-modules/ml-modules,src/main/ml-modules

This approach is useful to ensure that ml-gradle doesn't overwrite any changes you've made under build/mlBundle, as the mlPrepareBundles task won't be run. 

