One of the key features provided by the ml-java library is the ability to scan through a directory for REST API modules and load them via the correct Client REST API endpoint. This library currently supports loading the following kinds of modules:

1. Resource extensions
1. Assets - e.g. library modules
1. Search options
1. Transforms
1. Namespaces

The main class for this feature is DefaultModulesLoader, which implements the ModulesLoader interface. This class requires a ML Java API DatabaseClient to allow it to connect to a REST API server. It then has a "loadModules" method that takes a File, which should be a directory reference. The class then looks for certain subdirectories in this directory. These subdirectories mirror that of the [ML8 samplestack architecture](https://github.com/marklogic/marklogic-samplestack/tree/develop/database ""). 

By default, ml-gradle (via DefaultModulesLoader) looks in src/main/ml-modules. These are the subdirectories that DefaultModulesLoader will then look for:

1. /root - You store any modules here that aren't REST API options, services, transforms, or namespaces. The module will be loaded with a URI relative to "/root" (it won't have "/root" in the URI). 
1. /ext - You can also store any modules here too, just like "/root". What's the difference? "/ext" was actually supported first in an effort to mirror what the REST API suggests with its /v1/ext endpoint. But in practice, there's little value in storing modules under "/ext", so it's easier just to toss everything under "/root".
1. /options - Search options are stored here. The name of the file (minus the extension) is used to name the search options loaded into ML.
1. /services - Resource extensions are stored here. The name of the file (minus the extension) is used to name the resource extension. 
1. /transforms - Transforms are stored here. The name of the file (minus the extension) is used to name the transform.
1. /namespaces - A namespace file contains the namespace URI, and the name of the file (minus the extension, which can be anything) is used for the namespace prefix. 

Only loading modules that need loading
------------------
See [[Watching for module changes]] for more information on this topic. 

The /v1/ext endpoint in the ML Client REST API only allows for loading one module at a time, and thus loading hundreds of modules or more can take minutes. This isn't too painful for initializing an empty modules database, but it's unacceptable during a code-test cycle. 

To address this, DefaultModulesLoader keeps track of when it last loaded each module. This is done via a properties file in the "build" directory of the project (so that the properties file is not in version control). The path of the file is build/ml-last-installed-timestamp.properties. When DefaultModulesLoader tries to load a module, it first checks to see if the module's last-modified timestamp is greater than what is recorded in the properties file. If so, the module is loaded, and the properties file is updated. 

Because DefaultModulesLoader is also integrated with the test framework, the net effect is that during development, you can have the following cycle:

1. Create/modify one or more modules
1. Run a test to verify changes

No build step is needed - it's done automatically by the test framework (or by "gradle mlWatch", if you're running that task). 
