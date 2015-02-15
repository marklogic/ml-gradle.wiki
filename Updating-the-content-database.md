gradle mlUpdateContentDatabase

This task is implemented by UpdateDatabaseTask.groovy, and it is registered by MarkLogicPlugin. It is intended to be executed after you've made a change to the package configuration for your content database. It simply adds the database package to the application package and then re-installs the package.

By default, as specified in ManageConfig, this task expects to find a database package at src/main/xqy/packages/content-database.xml. This is often overridden though to take advantage of merging database config files together. See [[Merging database packages]] for more info. 