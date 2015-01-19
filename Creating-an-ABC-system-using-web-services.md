Creating an entire ABC system from scratch consist of obtaining and compiling the source code,
setting up the various services and defining various xml artifacts.

In order to help people getting started, we have created a number of guides giving a
quick introduction to the p2abcengine and documenting the steps necessary to deploy each of the various roles as a web service. The guides include some example xml artifacts and REST calls, which forms a working example of the capabilities of the p2abcengine. The example used throughout the guides have been compiled into a single tutorial, which can be executed automatically using shellscripts found in the _Code/core-abce/abce-services_ folder.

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