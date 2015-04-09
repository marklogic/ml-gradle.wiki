The page [[Loading modules]] describes how REST API modules - assets, options, services, and transforms - are loaded via the REST API.

But in the event that you have hundreds of assets, you most likely will want to use Content Pump for loading these modules, as loading them one by one via the REST API will be too slow. Content Pump is a good tool for loading assets, as these can be directly loaded into the modules database, whereas the other kinds of modules are best loaded via the REST API, which handles putting the modules into specific locations. 

For an example of loading assets via MLCP, see the [sample-project/build.gradle file](https://github.com/rjrudin/marklogic-java/blob/master/sample-project/build.gradle) - look for "mlLoadAssetsViaMlcp". 