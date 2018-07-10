Often, you need to re-use a code library in a project. Such code can be hosted in an artifact repository like JCenter, and then included with a simple "dependency" entry in build.gradle.

A package of re-usable code and configuration can be referenced in build.gradle as

    dependencies {
      mlRestApi "com.marklogic:sample:1.0"
    }

Once that dependency is added, when you run certain operations (notably mldeploy) the mlPrepareRestApiDependencies task will be run so that the downloaded code is placed on your mlModulesPath where it can then be loaded into MarkLogic.

### mlPrepareRestApiDependencies
This is a key sub-task, which will download the code based on the dependency, un-zip it, and place the various un-zipped directories on disk, and modify your mlModulesPath to include those when modules are loaded via mlLoadModules.

Typically, this is run automatically by the gradle dependency mechanism, such that it occurs before mlLoadModules. The overall effect is for certain packaged code to show up in the right place in your modules database, with you only having to specify the dependency in build.gradle.

The name of this sub-task suggests it is only for REST Extensions, because historically, it was added to support REST Extensions. However, code other than REST extensions can be used from an artifact repository using this mechanism.

You typically won't run mlPrepareRestApiDependencies directly (though you're free to do so; it doesn't actually install anything to MarkLogic, it just downloads and prepares the dependencies for installation). 

Note that if you don't have any mlRestApi dependencies declared, mlPrepareRestApiDependencies won't do anything.

## Use

This mechanism is very handy when you have dependencies on packages that contain JavaScript code, XQuery code, REST Extensions or other items which are intended to be re-used, and installed as a package.

One thing to be aware of - since mlLoadModules expects to find directories to configure in the "modulePaths" list property of "mlAppConfig", mlPrepareRestApiDependencies will add directories to that list - effectively instructing mlLoadModules to look in more places and find your packaged artifacts. 

## Configuration
Here's a sample of an mlRestApi dependency:

    dependencies {
      mlRestApi "com.marklogic:sample:1.0"
    }

The "prepared" depedencies will be unzipped under "build/mlRestApi" in your project directory. 

For an example of how to publish a package containing MarkLogic modules, see the [build.gradle file in the ml-unit-test project](https://github.com/marklogic-community/ml-unit-test). 