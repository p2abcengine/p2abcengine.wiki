As mentioned in [the User service guide](../wiki/The-User-service), a UI component is required to choose between
combinations of credentials when the user service is performing presentations. The identity service API
uses the input/output of the user service and simply chooses the first combination of credentials. This
service should therefore only be used for testing.

This guide will show how to compile and deploy the identity service using the generic web services
defined in the ABC-Engine code base.

To integrate the ABC-engine directly into an existing code base please look at 
[Integrating the ABC Engine](https://github.com/p2abcengine/p2abcengine/wiki/Integrating%20the%20ABC-Engine)

Code for the generic web services can be found in _Code/core-abce/abce-services_. This directory also
contains the example xml as individual files, scripts for building and setting up the web services, as well as a script for running an tutorial using _Curl_.
Note all the provided shell scripts in the code based are based tested and used on Linux and Mac OS X.

Make sure that all core-abce sources are compiled with
```
mvn install –DskipTests (optional use clean also if needed)
```
###Compiling the identity service

The web services can be built in two versions, one selfcontained (ie. containing an embedded jetty
webserver) and one containing only the abce-service and required libraries (which will have to be
deployed on some webserver like Tomcat).

Start by moving into

_Code/core-abce/abce-services_

**To build and deploy the selfcontained web service:**

Run
```
mvn -P selfcontained-identity-service install –DskipTests
```
This will produce a “war” file called _selfcontained-identity-service.war_ inside
_Code/core-abce/abce-services/target_

Copy this ”war” file to some deployment directory, move to that directory and run
```
java -jar selfcontained-identity-service.war [port]
```
Where [port] if the port number, on which you wish the service to run.

**To build the web service:**

To build the web service without an embedded webserver, run
```
mvn -P identity-service install –DskipTests
```
This will produce a “war” file called _identity-service.war_ inside
_Code/core-abce/abce-services/target_

You will have to refer to your webserver documentation on how to deploy this “war” file.

For the other guides to work, it is assumed that the service is deployed on port 9600 without any URL
prefixes. If you have deployed it on another port and/url, you will have to modify some of the URLs in
the [using the services guide](../wiki/Using-the-services).