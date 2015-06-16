### Clearing the modules database

gradle mlClearModules

Invokes the ClearModulesTask for clearing out all or most of the modules in a modules database. Useful for when you need to do a fresh load of modules because some of the ones in the modules database may have been deleted from your project. 

This task depends on mlDeleteModuleTimestampsFile, as it's almost always the case that when you clear all the modules, you also want to delete the properties file that keeps track of when modules were last loaded.