gradle mlMergeDatabasePackages

The purpose of this task is to merge two or more database package files together. This provides an easy way of sharing package files and avoiding duplication between them. 

This task requires a list of file paths to be provided. It then uses "default-content-database.xml" as a starting point, and then uses "content-database-transform.xsl" to merge in each of the packages at the given file paths (both of these files live in the [ml-app-deployer project](https://github.com/rjrudin/ml-app-deployer)). Since this task is registered by MarkLogicPlugin, you can configure it in the following manner:

    ext {
      mlAppConfig {
        databasePackageFilePaths = ["package1.xml", "package2.xml"]
      }
    }

You typically won't invoke this task directly - that's because all it does is produce a merged file. Instead, you'll want other tasks to depend on this task - e.g. any tasks that will install the database package. By default, MarkLogicPlugin makes mlUpdateContentDatabase and mlInstallApp depend on this task.