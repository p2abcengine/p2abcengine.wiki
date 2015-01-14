This guide will show how to communicate with the user service using the generic web services defined
in the ABC-Engine code base. It is assumed that the user service is already running on port 9200. If you
have followed the other guides, all necessary services should be running.

To integrate the ABC-engine directly into an existing code base please look at 
[Integrating the ABC Engine](https://github.com/p2abcengine/p2abcengine/wiki/Integrating%20the%20ABC-Engine)

Note all the provided shell scripts in the code based are based tested and used on Linux and Mac OS X.
###Using the user service during issuance
Issuance consists of a number of rounds where messages are passed between the user and issuer
services. As mentioned in [the User service guide](../../wiki/The-User-service), the user service requires a component for choosing
credential combinations. In the following we will use the identity service described in [the Identity service guide](../../wiki/The-Identity-service).

Issuance is started by the issuer producing an issuance message. This xml artifact is used as payload for
a REST call to:
```
HTTP POST http://localhost:9200/user/issuanceProtocolStep
Content-Type: “text/xml”
```
This call will return an xml artifact containing a number of credential combinations. This artifact
should be used as payload for a REST call to:
```
HTTP POST http://localhost:9600/identity/issuance/
Content-Type: “text/xml”
```
Which in turn will produce another xml artifact describing the choice. This xml artifact should be used
as payload for a REST call to:
```
HTTP POST http://localhost:9200/user/issuanceProtocolStepUi
Content-Type: “text/xml”
```
Finally an xml artifact containing an issuance message is produced. This should be sent to the issuer,
which will respond with a new issuance message as well as a boolean.

This process is repeated until the boolean returned in the final step is true, in which case only the first
step is performed.

###Using the user service during presentation
Presentation is more or less identical to issuance.

A presentation policy is produced by the verifier. This xml artifact is used as payload for a REST call
to:
```
HTTP POST http://localhost:9200/user/createPresentationToken
Content-Type: “text/xml”
```
This call will return an xml artifact containing a number of credential combinations. This artifact
should be used as payload for a REST call to:
```
HTTP POST http://localhost:9600/identity/presentation/
Content-Type: “text/xml”
```
Which in turn will produce another xml artifact describing the choice. This xml artifact should be used
as payload for a REST call to:
```
HTTP POST http://localhost:9200/user/createPresentationTokenUi
Content-Type: “text/xml”
```
Finally an xml artifact containing a presentation token is produced. This artifact can then be sent to the
verifier.