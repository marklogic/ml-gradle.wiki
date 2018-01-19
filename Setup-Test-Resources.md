If the _mlTestRestPort_ property is specified in your gradle.properties file and given a port number value, then the next time you deploy your MarkLogic application, the following additional resources are created.

* Test Database labelled _mlAppName_-test-content
  * The database properties are a replica of _mlAppName_-content
* Test Application Server labelled _mlAppName_-test
  * The application server properties are a replica of _mlAppName_
  * The database points to _mlAppName_-test-content
  * The modules database points to _mlAppName_-modules

An external test framework would delete all or a subset of content from the test database after each test execution.  Asserts would be made on the state of the test content database after each run.  

Gradle can also be used to [execute Java unit tests](https://docs.gradle.org/current/userguide/java_plugin.html#sec:java_test) through the Java plugin.  The [ml-junit project](https://github.com/rjrudin/ml-junit) gives you the capability to reset your test content database along with Assert statement to test your database state after each run.  

 

