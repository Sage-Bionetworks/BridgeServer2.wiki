### Install/Setup Software

**git** - _Mac:_ There's already a git executable in /usr/bin. You'll need to run git once to initialize git and all the developer tools you'll need. _Linux:_ ???

**[JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)** - This is pretty much required for all Java development.

On a Mac, if you use Oracle Java, you need to install [Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html).

You need to install these JARs to $JAVA_HOME/jre/lib/security/ If that doesn't work for you, you can search for the existing files at the root of your file system:

    find . -name local_policy.jar

You're replacing `local_policy.jar` and `US_export_policy.jar` in these folders.

**IDE of your choice** - I like [IntelliJ](https://www.jetbrains.com/idea/). Another popular choice is Eclipse.

**Maven** - This is the build system we use. Simplest way to install it is to install [MacPorts](http://www.macports.org/), and then run "sudo port install maven" to install.

**Redis** - Used by Bridge Server as a cache. _Mac:_ "sudo port install redis". Type "redis-server" to start.

**[MySQL Server](https://dev.mysql.com/downloads/mysql/)** - For local testing of SQL stuff. The alternative is to spin up an Amazon RDS instance.
* Note the username and password on install.
* To launch on OS X, go to System Preferences, MySQL, click Start MySQL Server. (Optionally, check/uncheck Automatically Start MySQL Server on Startup.)
* MySQL CLI comes with MySQL Server. To use, add /usr/local/mysql/bin to path. To connect, run "mysql -u (username) -p".
* On your first connect, you'll need to reset your password with "SET PASSWORD FOR '(username)'@'localhost' = PASSWORD('(new password)');"
* Optionally install [MySQL Workbench](https://dev.mysql.com/downloads/workbench/), a GUI for MySQL.

### Initial Setup

In your MySQL Workbench or an equivalent tool, run the command `CREATE DATABASE BridgeDB`.

Checkout the BridgeServer2 project from GitHub, either using "git clone" or by going through your IDE.

Before Bridge will run, you will need a local `~/BridgeServer2.conf` file with the passwords to the services the application uses (AWS, Stormpath, etc.). This is not in version control. If you work for Sage, contact a team member to get the contents of this file. If you are developing externally, you will need to create accounts and API keys with these external services in order for Bridge to work. See the `src/main/resources/BridgeServer2.conf` file for all the properties that are going to need to be created and set.

You'll also need to add the following 3 config lines:

    hibernate.connection.password = your password here
    hibernate.connection.url = jdbc:mysql://localhost:3306/your-db-name-here
    hibernate.connection.username = your username here

Finally, you will need to add the following three accounts to your `~/BridgeServer2.conf` file. The email addresses and passwords can be any values, but you must control the email addresses so you can verify the accounts. These accounts are used to access the system initially, but they should also be copied over to your `~/bridge-sdk.properties` file. The Bridge integration tests need these three accounts to run successfully against your local instance. **If you are starting Bridge in a public/production environment, you should delete these accounts once you have proper credentials created for system admins.**

    admin.email = your-value-here
    admin.password = your-value-here

    api.developer.email = your-value-here
    api.developer.password = your-value-here

    shared.developer.email = your-value-here
    shared.developer.password = your-value-here

**You cannot reuse an email address for the admin and API accounts.** Use a trick like myname**+developer**@email.com if you need a different address for the same email account.

### Running Bridge

Before running Bridge Server, make sure redis is running (see section above). Then, run "mvn spring-boot:run". This will take about a minute to launch the server and to bootstrap DynamoDB tables and MySQL tables.

_NOTE:_ If this step fails, you may not be able to run it again until you've resolved your problem, and deleted any records created in your Dynamo `Study`, `StudyConsent1` and `Subpopulation` tables. You may also need to clear your Redis cache, depending on how far you proceeded before encountering an error. The DDB bootstrapper will by default create your DynamoDB tables (and all other AWS resources) in US West (N Virginia).

### Debugging

Run `mvn spring-boot:run -Drun.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5005"`

This will start the Bridge server running on port 9000 with remote debugging on port 5005 (the default debugging port in most IDEs). For examples of requests to send, see our [API docs](https://developer.sagebridge.org/articles/rest.html). To send raw HTTP requests, use curl, wget, or a tool like [Postman](https://www.getpostman.com/).