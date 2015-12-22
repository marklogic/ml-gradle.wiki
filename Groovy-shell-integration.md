[Groovy Shell](http://www.groovy-lang.org/groovysh.html), also known as groovysh, is a command-line application which  allows for scripting in Groovy. And a [Gradle plugin exists](https://github.com/tkruse/gradle-groovysh-plugin) for running groovysh from Gradle. So if you like using ml-gradle for interacting with the MarkLogic Management API via Gradle on a task-driven basis, why not leverage all the same features for interacting with the Management API on an ad hoc basis in a scripting environment?

ml-gradle, with ml-app-deployer, now provides support for Groovy-based scripting against the Management API. The code is currently on the feature/resource-api branch in each project, with the bulk of it being in [the ml-app-deployer branch](https://github.com/rjrudin/ml-app-deployer/tree/feature/resource-api/src/main/java/com/rjrudin/marklogic/mgmt/api). 

From a high level, the API is simple - there's an instance of the API class that provides methods for obtaining instances of classes that subclass the Resource class. The Resource class provides common methods like "save", "list", and "delete", and subclasses have resource-specific methods, such as the Database class has "merge" and "clear" methods. 

Below is a quick overview of what you can do. To try this out, just do the following:

1. Clone this repository
1. cd examples/shell-project

### Running the shell
    gradle -q shell
When you run this, ml-gradle (in the MarkLogicPlugin class) will setup some useful objects for you to use, most notably an instance of the API class, which is a facade-style class for interacting with the Management API at a high level.

### See all the variables
    :show variables
This is a [groovysh command](http://www.groovy-lang.org/groovysh.html#GroovyShell-show) for seeing all the variables that are active in the shell. This is a nice way to see exactly what ml-gradle loaded for you. The API instance mentioned above has a name of "ml".

### Inspect a variable
    :inspect (name of variable)
This is a very helpful [groovysh command](http://www.groovy-lang.org/groovysh.html#GroovyShell-inspect) that pops open a little dialog that shows all the properties and methods of a variable.

### Inspect the ml API object
    :inspect ml
This is an easy way to see all the methods you have at your disposal via the ml object.

### Connect to another Mgmt API
    :ml.connect("host")
    :ml.connect("host", "managerUsername", "managerPassword")
    :ml.connect("host", "managerUsername", "managerPassword", "adminUsername", "adminPassword")
By default, the API object will connect to the host in your gradle.properties file, using the standard ml-gradle properties to determine who your manage-admin user is and who your admin user is. But once you're in the shell, you can use the connect method to connect to any ML cluster. The first method above assumes that the username/password combos are the same as your current connection.

### Create a database
    db = ml.db("my-db")
This expression instantiates a new instance of the Database class with a variable name of "db". It's not saved yet - to do that, just call:

    db.save()

But you may want to modify some of the properties first, in which case you may want to inspect the db variable:

    :inspect db

And then modify some properties:

    db.wordSearches = true
    db.maintainLastModified = true
    db.save()

### Get a database

When you call "ml.db(name)", the API will see if the database exists, and if so, it will populate the Database object based on the JSON it gets from the Management API:

    db = ml.db("my-db")

And you can then print out the JSON:

    db.json

This works for any other resource too.

### See all the databases
    ml.db().list()

This works for any other resource too.

### Attaching a forest to a database

The API offers a few ways to do this - you can do it in multiple steps:

    db = ml.db("my-db") // assuming it exists already
    f1 = ml.forest("my-forest-1")
    f1.save()
    f2 = ml.forest("my-forest-2")
    f2.save()
    db.addForest(f1)
    db.addForest(f2)
    db.save()

Or you could use some convenience methods on the Database class:

    db.attach(f1)
    db.attach(f2)

Or you could create the forest and attach it in one step:

    db.attachNewForest("my-forest-1")
    db.attachNewForest("my-forest-2")

### Create a REST API application

A REST API application is different from a Database or a Forest or any other resource - it's not really a resource, it's a collection of resources. So while there's a "RestApi" class, it's not a resource, it's just a Java class for configuring a new REST API application. The API then has methods for quickly creating a REST API application:

    ml.createRestApi("my-app")
    ml.createRestApi("my-app", 8008)

Or you can instantiate a RestApi object and configure it before saving it:

    app = ml.restApi("my-app")
    app.forestsPerHost = 2
    app.port = 8008
    app.save()

### Create an app server

Very similar to working with databases and forests:

    s = ml.server("my-server") // or ml.server("my-server", port)
    s.port = 8010
    s.serverType = "odbc"
    s.save()

### Create users and roles and other security resources

After reading what's above, this should be just what you expect:

    user = ml.user("my-user")
    user.description = "Just more examples of configuring resource objects and saving them"
    user.save()
    role = ml.role("my-role")
    role.save()
    user.addRole(role)
    user.save()

### Adding/remove trace events
The vast majority of the time, ML apps are deployed to the "Default" group, so the API object has some convenience methods for adding and removing trace events on the Default group:

    ml.trace("my-trace-1", "my-trace-2")
    ml.untrace("ml-trace-2")

### Restarting the cluster
    ml.restart()

Or:

    ml.cluster().restart()

With the latter exposing a Cluster object that you can then do other things with. 