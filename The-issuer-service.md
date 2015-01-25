This guide will show how to setup an Issuer service using the generic web services defined in the
ABC-Engine code base. By the end of this guide, you should be able to deploy an web service based
ABC-engine, accessible using REST calls.

To integrate the ABC-engine directly into an existing code base please look at 
[Integrating the ABC Engine](https://github.com/p2abcengine/p2abcengine/wiki/Integrating%20the%20ABC-Engine)

This page explain the details of setting up the different needed parts in order to integrate with an ABC-
Engine.

Code for the generic web services can be found in _Code/core-abce/abce-services_. This directory also
contains scripts for building and setting up the web services as well as a script for running an tutorial.
This guide explains the steps that are needed to setup an issuer service.

Note all the provided shell scripts in the code based are based tested and used on Linux and Mac OS X.
Make sure that all core-abce sources are compiled with
```
mvn install –DskipTests (optional use clean also if needed)
```

### Compiling the issuer service
The web services can be built in two versions, one selfcontained (ie. containing an embedded jetty
webserver) and one containing only the abce-service and required libraries (which will have to be
deployed on some webserver like Tomcat).

Start by moving into

_Code/core-abce/abce-services_

**To build and deploy the selfcontained web service:**

Run
```
mvn -P selfcontained-issuance-service install
```
This will produce a “war” file called _“selfcontained-issuance-service.war”_ inside
_code/core-abce/abce-services/target_

Copy this ”war” file to some deployment directory, move to that directory and run
```
java -jar selfcontained-issuance-service.war [port]
```
Where [port] is the port number, on which you wish the service to run.

**To build the web service:**

To build the web service without an embedded webserver, run
```
mvn -P issuance-service install
```
This will produce a “war” file called _issuance-service.war_ inside
_code/core-abce/abce-services/target_

You will have to refer to your webserver documentation on how to deploy this “war” file.

For the rest of this guide, it is assumed the web service is deployed on port 9100 without any URL
prefixes. If you have deployed it on another port and/url, you will have to modify some of the URLs in
the following.

### Setup System Parameters
When setting up a new system we first need to define the system parameters for the issuer (as well as
the entire ABC system). This is done by calling
```
HTTP POST http://localhost:9100/issuer/setupSystemParameters/?keyLength=1024
Content-Type: “text/xml”
```
The _securityLevel_ parameters corresponds to the bit size of a symmetric key and can be changed if a
more secure system is desired. The call will return a xml structure called “systemparameters”. This artifact should be stored in a file and must be distributed to all the other services.

### Create Credential Specification
Before the issuer service can issue any credentials, it must know the credential specification. The
credential specification must therefore be defined by creating a xml structure like the following (a copy of this xml file can be found in _abce-services/tutorial-resources_):
```
<abc:CredentialSpecification xmlns:abc="http://abc4trust.eu/wp2/abcschemav1.0"
Version="Version 1.0"
KeyBinding="true"
Revocable="true"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://abc4trust.eu/wp2/abcschemav1.0 ../../../../../../../../abc4trust-
xml/src/main/resources/xsd/schema.xsd">
<abc:SpecificationUID>http://MyFavoriteSoccerTeam/tickets/vip</abc:SpecificationUID>
<abc:FriendlyCredentialName lang="en">VIP ticket to soccer
match</abc:FriendlyCredentialName>
<abc:FriendlyCredentialName lang="da">VIP billet til
fodboldkamp</abc:FriendlyCredentialName>
<abc:DefaultImageReference>http://MyFavoriteSoccerTeam/tickets/vip/img</abc:DefaultImageRefe
rence>
<abc:AttributeDescriptions MaxLength="256">
<abc:AttributeDescription
Type="http://abc4trust.eu/wp2/abcschemav1.0/revocationhandle" DataType="xs:integer"
Encoding="urn:abc4trust:1.0:encoding:integer:unsigned"/>
<abc:AttributeDescription Type="FirstName" DataType="xs:string"
Encoding="urn:abc4trust:1.0:encoding:string:sha-256">
<abc:FriendlyAttributeName lang="en">Name</abc:FriendlyAttributeName>
<abc:FriendlyAttributeName lang="da">Fornavn</abc:FriendlyAttributeName>
</abc:AttributeDescription>
<abc:AttributeDescription Type="LastName" DataType="xs:string"
Encoding="urn:abc4trust:1.0:encoding:string:sha-256">
<abc:FriendlyAttributeName lang="en">Lastname</abc:FriendlyAttributeName>
<abc:FriendlyAttributeName lang="da">Efternavn</abc:FriendlyAttributeName>
</abc:AttributeDescription>
<abc:AttributeDescription Type="Birthday" DataType="xs:date"
Encoding="urn:abc4trust:1.0:encoding:date:unix:signed">
<abc:FriendlyAttributeName lang="en">Birthday</abc:FriendlyAttributeName>
<abc:FriendlyAttributeName lang="da">Fødselsdato</abc:FriendlyAttributeName>
</abc:AttributeDescription>
<abc:AttributeDescription Type="Matchday" DataType="xs:date"
Encoding="urn:abc4trust:1.0:encoding:date:unix:signed">
<abc:FriendlyAttributeName lang="en">Matchday</abc:FriendlyAttributeName>
<abc:FriendlyAttributeName lang="da">Kamp dag</abc:FriendlyAttributeName>
</abc:AttributeDescription>
<abc:AttributeDescription Type="MemberNumber" DataType="xs:integer"
Encoding="urn:abc4trust:1.0:encoding:integer:unsigned">
<abc:FriendlyAttributeName lang="en">VIP member id</abc:FriendlyAttributeName>
<abc:FriendlyAttributeName lang="da">VIP medlems
nummer</abc:FriendlyAttributeName>
</abc:AttributeDescription>
</abc:AttributeDescriptions>
</abc:CredentialSpecification>
```
This defines a (revocable) credential for a sports ticket, where the attributes _name_, _lastname_,
_birthday_, _matchday_ and _membernumber_ is used. Note that there also is a revocation handle
attribute, which is required when the credential is revocable.

The credential specification has to be stored at the Issuer. This is done by using the credential
specification as payload for a HTTP PUT to the issuer.
```
HTTP PUT http://localhost:9100/issuer/storeCredentialSpecification/ [cred spec uid]
Content-type: “text/xml”
```
Where [cred spec uid] is the URL-encoded credential specification uid, eg. _http%3A%2F%2FMyFavoriteSoccerTeam%2Ftickets%2Fvip_

This will return a xml structure containing a boolean indicating if the operation was successful.
### Setup Issuer Parameters
The final step in setting up an issuer, is to generate the issuer parameters. First create a xml structure
like the following (again, a copy of the file can be found in _abce_service/tutorial-resources_):
```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<abc:IssuerParametersInput 
   xmlns:abc="http://abc4trust.eu/wp2/abcschemav1.0"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
   xsi:schemaLocation="http://abc4trust.eu/wp2/abcschemav1.0 ../../../../../../../../abc4trust-xml/src/main/resources/xsd/schema.xsd"
   Version="1.0">
  <abc:ParametersUID>http://ticketcompany/MyFavoriteSoccerTeam/issuance:idemix</abc:ParametersUID>
  <abc:FriendlyIssuerDescription lang="en">Issuer parameters for MyFavoriteSoccerTeam</abc:FriendlyIssuerDescription>
  <abc:FriendlyIssuerDescription lang="da">Issuer parameters for MyFavoriteSoccerTeam</abc:FriendlyIssuerDescription>
  <abc:AlgorithmID>urn:abc4trust:1.0:algorithm:idemix</abc:AlgorithmID>
  <abc:CredentialSpecUID>http://MyFavoriteSoccerTeam/tickets/vip</abc:CredentialSpecUID>
  <abc:HashAlgorithm>urn:abc4trust:1.0:hashalgorithm:sha-256</abc:HashAlgorithm>
  <abc:RevocationParametersUID>http://ticketcompany/revocation</abc:RevocationParametersUID>
</abc:IssuerParametersInput>
```
This describes the UID of the issuer parameters, the algorithm to use (Idemix in this case), which
credential specification to use and other relevant information for generating the issuer parameters.
Make a HTTP POST call, using the newly created xml as payload.
```
HTTP POST http://localhost:9100/issuer/setupIssuerParameters/
Content-type: “text/xml”
```
This call will generate the various key material and return the issuer parameters as an xml artifact.
Store the returned xml structure as _issuerparameters.xml_ and distribute it to the other services.

### Storing revocation authority parameters
This step can be skipped if the credential specification does not use revocation. In order for revocation
to work, the issuer must also contain a set of revocation authority parameters. These are generated by
the revocation authority and distributed as an xml artifact. They are stored in the issuer by calling
```
HTTP PUT http://localhost:9100/issuer/storeRevocationAuthorityParameters/[revocation authority uid]
Content-Type: “text/xml”
```
Where [revocation authority uid] is the URL-encoded revocation autority uid, eg. _http%3A%2F
%2Fticketcompany%2Frevocation_

This will return a xml structure indicating if the operation was successful.
### Done
This complete the setup of an Issuer service, which is now ready to issue credentials. Instructions on
setting up the other services will be explained in another guide.