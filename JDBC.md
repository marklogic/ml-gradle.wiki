This page is being used to capture rough notes for accesing MarkLogic via JDBC

Making [JDBC](https://en.wikipedia.org/wiki/Java_Database_Connectivity) connections to MarkLogic

B.L.U.F.
The [PostgreSQL JDBC](https://jdbc.postgresql.org/documentation/head/index.html) type 4 driver can be used to connect to the MarkLogic ODBC server. 
The JDBC driver supports SQL queries to MarkLogic Server from a wide variety of clients.

Tl;dr
https://jdbc.postgresql.org/download/postgresql-42.1.4.jar
Driver Name: "org.postgresql.Driver"
Driver URL: "jdbc:postgresql://sbml:8012/?preferQueryMode=simple"

In ML9 MarkLogic provides a read only SQL engine and an ODBC server over TCP/IP. The SQL supported by the core SQL engine is SQL92, with the addition of SET, SHOW, and DESCRIBE statements. MarkLogic SQL enables you to connect Bussiness Intelligence (BI) anaysis and reporting tools, such as BI Publisher, to report your data. Combinining template driven extraction (TDE) https://docs.marklogic.com/guide/app-dev/TDE and bussiness intellegence tools allows access to structured and unstructured data for analysis and reporting.

[As of JDK 8 the JDBC/ODBC bridge is no longer supported. ](https://docs.oracle.com/javase/7/docs/technotes/guides/jdbc/bridge.html)
The class sun.jdbc.odbc.JdbcOdbcDriver has been removed. Work arounds on the Windows platform have been proposed, but are discouraged.

JDBC Driver
With a JDBC driver for MarkLogic you can write applications in JAVA or use applications that support JDBC for connecting to databases. The PostgreSQL JDBC driver front end on the client connects with an ML ODBC server by means of the PostgreSQL network message protocol. The server returns the relational-style data needed by the clieent such as BI applications to build reports. This JDBC solution elminates the need for a client side ODBC manager and driver since the JDBC driver speaks directly to the native ODBC server protocol.

Architecture:

`User Application`
`JDBC Driver: PostgreSQL JDBC`
`<TCP/IP with PostgreSQL message protocol>`
`MarkLogic ODBC Server`
`SQLCore`
`SQLite`
`MarkLogic server core`

Setup an ODBC server in MarkLogic using Basic authentication (Digest is not currently supported by the driver). https://docs.marklogic.com/guide/admin/odbc
The default is Digest so change the value to Basic.

Download:
PostgreSQL JDBC 4.2 Driver, 42.1.4
https://jdbc.postgresql.org/download/postgresql-42.1.4.jar

Be sure to include the jar in your classpath.
Configure the connect Class.forName and connection string URL:
Driver Name: "org.postgresql.Driver"
Driver URL: "jdbc:postgresql://host:port/?preferQueryMode=simple"

You must configure the query mode to use simple queries without parsing, bindings, and using text mode only.
preferQueryMode=simple

If you receive the error message: ERROR: XDMP-INTERNAL: Internal error: 'D': no such portal ""
Be sure to check the connection string for typos: preferQueryMode=simple

readonly=true can optionally be configured since MarkLogic only supports read-only operations over SQL.
Driver URL: "jdbc:postgresql://sbml:8012/?preferQueryMode=simple&readonly=true"

For logging and debugging loggerLevel=TRACE or loggerLevel=DEBUG can be configured to see driver-level messages on the client.

For a full list of options supported by the driver see:
https://jdbc.postgresql.org/documentation/head/connect.html#connection-parameters

`import java.sql.*;`
`public class Test {`
    `public static void main (String[] args) {`
        `try {`
            `Class myClass = Class.forName("org.postgresql.Driver");`
            `System.out.println("Before getConnection");`
            `DriverManager.setLogStream(System.out);`
            `Connection conn = DriverManager.getConnection("jdbc:postgresql://host:port/?preferQueryMode=simple","user","pw");`
            `System.out.println("Connected successfully");`
            `// JAVA SQL code`
            `Statement stmt = conn.createStatement();`
            `String sql = "SELECT SCHEMA, NAME FROM SYS_TABLES";`
            `System.out.println("Before executeQuery");`
            `ResultSet rs = stmt.executeQuery(sql);`
            `System.out.println("Extract data from ResultSet");`
            `while(rs.next()){`
                `String schema = rs.getString("SCHEMA");`
                `String name = rs.getString("NAME");`

                `System.out.print("SCHEMA: " + schema);`
                `System.out.print(", NAME: " + name);`
                `System.out.print("\n");`
            `}`
            `rs.close();`
        `}`
        `catch (Exception e) {`
            `e.printStackTrace();`
        `}`
    `}`
`}`

The MD5 hash method does not match the Digest method in MarkLogic.
Encription can be accomplished with ssl=true using certificates discussed [here.](https://basildoncoder.com/blog/postgresql-jdbc-client-certificates.html)

For SSL connections, you have several options:
* Import the self-signed cert into java's keystore
* or use the non-validating ssl factory
* or use LibPQFactory

The JDBC driver provides an option to establish a SSL connection without doing any validation. For SSL connections with a non-validating certificate such as a self-signed server certificate generated by a MarkLogic certificate template.

First configure MarkLogic Server for SSL
1. Set Basic Authentication
2. Create a MarkLogic Server security certificate template
3. Set the SSL certificate template name on the ODBC application server
Then use the connection string: "jdbc:postgresql://host:port/?ssl=true&sslfactory=org.postgresql.ssl.NonValidatingFactory&preferQueryMode=simple"
or
"jdbc:postgresql://host:port/?ssl=true&sslfactory=org.postgresql.ssl.NonValidatingFactory&preferQueryMode=simple&loggerLevel=TRACE"

The org.postgresql.ssl.jdbc4 package includes the LibPQFactory class which handles .crt files
"jdbc:postgresql://host:port/?ssl=true&sslfactory=org.postgresql.ssl.jdbc4.LibPQFactory&sslmode=verify-ca&sslrootcert=certificate.crt&preferQueryMode=simple&loggerLevel=TRACE"

For debugging SSL, add -Djavax.net.debug=SSL to your JAVA command line.

