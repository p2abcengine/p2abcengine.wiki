Creating an entire ABC system from scratch consist of obtaining and compiling the source code,
setting up the various services and defining various xml artifacts.

In order to help people getting started, we have created a number of guides giving a
quick introduction to the p2abcengine, the various roles in the system and documenting the steps necessary to deploy each of the roles as a web service. For each role we have described the various REST calls for the web service and also provided some example xml that can be used as input. 

For convenience, the examples used in the guides have been combined to an automatic tutorial, which can be found in the _Code/core-abce/abce-services_ folder. The tutorial shows how to use _curl_ to invoke the web services using the supplied xml aritifacts.

If you wish to integrate the p2abcengine directly into Java code, refer to [this guide.](https://github.com/p2abcengine/p2abcengine/wiki/Integrating%20the%20ABC-Engine)

The [overview](https://github.com/p2abcengine/p2abcengine/wiki/Overview) aims to give a give a quick overview of the various roles in an ABC system as well as explains the general workflow of setting them up. Furthermore it explains the example scenario of a soccer club which wishes to issue ticket credentials.

The [How-to build the ABCE guide](https://github.com/p2abcengine/p2abcengine/wiki/How-to-Build-the-ABC-Engine) explains where the source code can be obtained and how to
compile it.

The [Issuer service guide](https://github.com/p2abcengine/p2abcengine/wiki/The-issuer-service) explains how to setup an issuer service.

The [Revocation service guide](https://github.com/p2abcengine/p2abcengine/wiki/The-Revocation-service) explains how to setup a revocation authority service.

The [Inspector service guide](https://github.com/p2abcengine/p2abcengine/wiki/The-Inspector-service) explains how to setup an inspector service.

The [Verifier service guide](https://github.com/p2abcengine/p2abcengine/wiki/The-Verification-service) explains how to setup a verifier service.

The [User service guide](https://github.com/p2abcengine/p2abcengine/wiki/The-User-service) explains how to setup a user service.

The [Identity service guide](https://github.com/p2abcengine/p2abcengine/wiki/The-Identity-service) explains how to setup an identity service.

Finally the [using the services guide](https://github.com/p2abcengine/p2abcengine/wiki/Using-the-services) explains how the user service communicates with the identity service.