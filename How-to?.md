1. Prerequisites:
 + Maven 3 (Reference: http://maven.apache.org/ref/3.0/)
 + JDK 8 (Reference: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

2. How to import source code into Eclipse project:
 + Execute the following command from the command prompt to build the application:

       mvn eclipse:eclipse -Dwtpversion=2.0

 + Open Eclipse and choose Import Existing Projects into Workspace.

- Or -

 + Open Eclipse and search for Maven then choose import existing projects.

3. How to build and run the application:
 + Execute the following command from the command prompt to build the application:

        mvn clean install

 + To run the application, execute the following command:

        mvn tomcat7:run

4. Access the application from browser at this address: `http://localhost:8080/example/`
