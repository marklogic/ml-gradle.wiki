[Groovy Shell](http://www.groovy-lang.org/groovysh.html), also known as groovysh, is a command-line application which  allows for scripting in Groovy. And a [Gradle plugin exists](https://github.com/tkruse/gradle-groovysh-plugin) for running groovysh from Gradle. So if you like using ml-gradle for interacting with the MarkLogic Management API via Gradle on a task-driven basis, why not leverage all the same features for interacting with the Management API on an ad hoc basis in a scripting environment?

ml-gradle, with ml-app-deployer, now provides support for Groovy-based scripting against the Management API. The code is currently on the feature/resource-api branch in each project, with the bulk of it being in [the ml-app-deployer branch](https://github.com/rjrudin/ml-app-deployer/tree/feature/resource-api/src/main/java/com/rjrudin/marklogic/mgmt/api). 

Below is a quick overview of what you can do.

### Running the shell
    gradle -q shell
When you run this, ml-gradle (in the MarkLogicPlugin class) will setup some useful objects for you to use, most notably an instance of the API class, which is a facade-style class for interacting with the Management API at a high level.

### See all the variables
    :show variables
This is a [groovysh command](http://www.groovy-lang.org/groovysh.html#GroovyShell-show) for seeing all the variables that are active in the shell. This is a nice way to see exactly what ml-gradle loaded for you. The API instance mentioned above has a name of "ml".

### Inspect a variable
    :inspect (name of variable)
This is a very helpful [groovysh command](http://www.groovy-lang.org/groovysh.html#GroovyShell-inspect) that pops open a little dialog that shows all the properties and methods of a variable.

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

### Adding a forest to a database



