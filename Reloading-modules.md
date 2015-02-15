gradle mlReloadModules

This task simply combines mlClearModules and mlLoadModules together. This is useful to invoke when you want to ensure you have a clean modules database - i.e. some modules may have been deleted from your version control system, but they're still hanging out in your modules database. 