"gradle mlWatch" - invokes the WatchTask. 

This runs an infinite loop, checking every second for modifications in the application's set of configuration paths. This is a useful task to run when you're developing modules and you only want to load what you've created/modified, and you don't want to have to run a command after every change to load your modules. 

See [[How modules are loaded]] for information on how modules are actually loaded. 

Note that this does not yet account for deleted modules - i.e. it won't delete the corresponding module from the modules database. 