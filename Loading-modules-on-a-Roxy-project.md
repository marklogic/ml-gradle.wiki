As of version 2.2.0, you can use "mlWatch" to load asset modules on a Roxy project, which includes substituting Roxy properties for tokens in your modules. Note this works on "asset modules" - i.e. the ones under /ext - it does not yet work on REST API services or transforms. 

ml-gradle uses Spring's [PropertyPlaceholderHelper](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/util/PropertyPlaceholderHelper.html) to load properties, which means that properties can refer to one another, and Spring will resolve all of that for you. 

By default, ml-gradle will load properties in order from the following Roxy files:

- deploy/default.properties
- deploy/build.properties
- deploy/local.properties

If necessary, you can modify this by doing some surgery in your build.gradle file:

    ext {
      def ps = new com.marklogic.client.modulesloader.tokenreplacer.FilePropertiesSource(new File("deploy/custom.properties"))
      mlAppDeployer.getCommand("LoadModulesCommand").modulesLoader.xccAssetLoader.moduleTokenReplacer.addPropertiesSource(ps)
    }

What that's saying is - given the object that performs deployments (mlAppDeployer), get me the command that loads modules, then get me the ModulesLoader object that it uses, and then get me the XccAssetLoader that it uses to load asset modules, and then get me the ModuleTokenReplacer that it uses to replace tokens in modulese, and then I'll add a new properties source, based on a File. A little complicated, but of course the nice thing is that with Gradle, we can always manipulate the internals of the ml-gradle directly in build.gradle. 