**Developer Guide**

This page provides instructions for working with the OpenHDS source code with Eclipse.

    Checkout the OpenHDS Source Code
    Eclipse IDE Setup
    Debugging with Eclipse
    Database Access

**Checkout OpenHDS Source Code**
Windows Host

    Install a Git client, we recommend: msysgit
        If you are not familiar with Git or version control systems (VCS), please take the time to review the Git documentation at http://git-scm.com/documentation
    If you installed msysgit, open the Git Bash shell
    Clone the OpenHDS core repository: git clone https://github.com/SwissTPH/openhds-server

**Prerequisite Software**

    Install Java SE JDK 7
        Make sure you install the JDKand not the JRE.
        Run the installer
        Set the JAVA_HOME environment variable to point to the root of the JDK installation
            Navigate to Start -> Control Panel -> System -> Advanced, then click Environment Variables.
            Under User Variables, click New
            Use JAVA_HOME for Variable Name
            Set Variable Value to the path of the JDK, by default it should be: C:\Program Files\Java\jdk1.7.0_01 (depending on which version of the JDK you install, the numbers may differ slightly)
        Verify the environment variable was set by navigating to Start -> Run, then type: cmd
        In the command prompt, type: echo %JAVA_HOME%
            It should output the path that was placed in the Variable Value field

 Microsoft Windows XP [Version 5.1.2600] (C) Copyright 1985-2001 Microsoft Corp.

C:\Documents and Settings\User>echo %JAVA_HOME% C:\Program Files\Java\jdk1.7.0_01 

    Install Maven (Last tested version was Maven 3.0.4)
        Follow the installation instructions
        Requires JAVA_HOME environment variable to be set

**Configure database**

Update the web/src/main/resources/database.properties file. The web/src/main/webapp/getting-started/database-configuration.pdf document documents this.
Build project

This extra step is sometimes necessary (and must sometimes be repeated) to solve dependency problems:
close Eclipse
run mvn clean install from the openhds repository root directory
Run project directly with maven

```
navigate to the 'web' folder:

cd $OPENHDS_DIRECTORY cd web
run in debug mode:

mvn jetty:run ```

Now open http://localhost:8080/openhds2/ in a web browser, and log in as admin (default password is test).
Eclipse IDE Setup

Using an integrated development environment can speed things up significantly. Using an IDE such as Eclipse isn't strictly required, but it is highly recommended.

    We recommend Eclipse IDE for Java Developers
    Configure Eclipse Workspace for Maven ```
    Make eclipse workspace aware of your local maven repository

$ mvn eclipse:configure-workspace -Declipse.workspace= ``` Note: For details on the Maven Eclipse plugin, check out http://maven.apache.org/plugins/maven-eclipse-plugin/index.html * Import Projects into Eclipse * File -> Import -> Maven -> Existing Maven Projects * Browse and select the OpenHDS Folder you checked out the source code to * Uncheck copy projects into workspace * Verify all projects are checked and click Finish
Debugging with Eclipse

You can configure the project to run in debug mode

    Run -> External Tools -> External Tools Configurations..
        Right click Program from the left menu, and select New from context menu
        Provide a name for the configuration
        In the Location field, enter the path to mvnDebug:
        (Windows)
            select Browse File System...
            Browse the the directory where you installed Maven
            Open the bin folder inside your Maven directory
            Select, and Open mvnDebug.bat
        (Linux)
            enter which mvnDebug in a shell
            this should give you the full path (assuming maven is installed and added to your PATH variable)
            copy the result to the location field
        In the Working Directory field, select Browse Workspace...
        Select the web project and hit OK
        Under the Arguments field, type: clean jetty:run
        Hit Apply and then Run
    Now, go to Run -> Debug Configurations...
        Right click Remote Java Application from left menu, and select New from context menu
        In the Project field, click Browse...
        Select the web project
        Be sure to check Allow termination of remote VM
        Click Apply and then Debug

This will start the web project in debug mode
Database Access

It's often helpful to have access to the database when you are developing to verify changes are working correctly. You have 2 options for looking at the database.

1) You can configure the web project to use the MySQL database in the database.properties file. Then, you can use a tool like MySQL Workbench to look at the database.

2) You can use the H2 in-memory database, and the H2 console to interact with the database.

    Download the H2 database zip from http://www.h2database.com/html/main.html
    Unzip the contents
    Open the folder where you unzipped the contents, you should see a bin folder
    In the bin folder, double click the h2-1.x.xxx.jar file (x.xxx will be replaced by numbers)
    In the OpenHDS web project folder, edit the file: src/main/resources/database.properties
    Change the contents of the file to look like: dbDriver=org.h2.Driver hibernateExport=create dbUser=sa hibernateShowSql=true dbUrl=jdbc:h2:tcp://localhost/mem:openhds dbType=H2 dbPass= hibernateDialect=
    Start the H2 console: On Windows, a Yellow icon will appear near the clock. Right click and select H2 Console
    Change the JDBC URL to jdbc:h2:tcp://localhost/mem:openhds
    Hit Connect
    You should now be presented with the H2 Console
