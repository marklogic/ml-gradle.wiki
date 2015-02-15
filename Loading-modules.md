gradle mlLoadModules

The purpose of this task is to use the Client REST API to load modules from one or more directory paths. This task is implemented by LoadModulesTask.groovy, and it's registered by MarkLogicPlugin. This work of loading modules is handled by the DefaultModulesLoader class found in the ml-java module. See [[How modules are loaded]] for more information. 

In case you have many (perhaps hundreds) of asset modules in your application - assets are the modules stored under the /ext folder in a REST API application - see [[Loading assets via Content Pump]] for information on speeding up the loading process. 

By default, this task looks in the src/main/xqy directory for modules to load via the MarkLogic Service Extension REST API. This can be customized in the build.gradle file by modifying the "modulePaths" property in "mlAppConfig" (an instance of AppConfig added by MarkLogicPlugin). For example, a project may have both application modules and test modules that need to be loaded for testing purposes. The build.gradle for such a project would have the following script:

    ext {
      mlAppConfig {
        modulePaths = ["src/main/xqy", "src/test/xqy"]
      }
    }
