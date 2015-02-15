gradle mlClearModules

Invokes the ClearModulesTask for clearing out all or most of the modules in a modules database. Useful for when you need to do a fresh load of modules because some of the ones in the modules database may have been deleted from your project. 

This task depends on mlDeleteModuleTimestampsFile, as it's almost always the case that when you clear all the modules, you also want to delete the properties file that keeps track of when modules were last loaded. 

You can specify an array of module paths to exclude from deletion - e.g.:

`mlClearModules.excludes = ['/first/path/module.xqy', '/second/path/module.xqy']`

If you configure the "excludes" property, then every module in the modules database except for those in the array will be deleted. This is often useful for when you have a custom rewriter and you don't want it deleted, as doing so would break your REST API server. 