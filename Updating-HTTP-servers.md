gradle mlUpdateHttpServers

This task is implemented by UpdateHttpServerTask.groovy, and it is registered by MarkLogicPlugin. 

This task is useful for when you want to modify the HTTP server that's created when mlInstallApp creates a new REST API server. Some common reasons for modifying it:

1. You want to specify a different rewriter or error handler
1. You want to specify a default user
1. You want to change the authentication scheme

Unlike mlUpdateContentDatabases, which you may run somewhat frequently as you're making changes to your database configuration, you probably will not run this task directly very often. Instead, it's more likely that you'll include this in the "dependsOn" attribute of "mlPostDeploy". That's because you can't control the HTTP server configuration when mlInstallApp is creating a REST API server, and thus, you'll need to modify it after you've installed. 
