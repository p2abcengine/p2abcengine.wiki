## Privacy-Preserving Attribute-Based Credential Engine



We all increasingly use electronic services in our daily lives. To do so, we have no choice but to provide plenty of personal information for authorisation, billing purposes, or as part of the terms and conditions of service providers. Dispersing all these personal information erodes our privacy and puts us at risk of abuse of this information by criminals.

Privacy-friendly authentication mechanisms such as private credentials (e.g., Identity Mixer and U-Prove) and group signatures allow users to minimize the information they disclose about themselves while at the same time offering strong authentication.  For instance, if electronic identity (eID) cards were realised with private credentials, then teenagers possessing such eID cards could log onto a teenage chat room just proving that they are indeed 12-15 years of age without revealing any other information stored on the card such as their name or address.

The various cryptographic realizations of privacy-friendly authentication mechanisms  vary largely in the features they offer and in how these features are realized. Some features such as revocation or de-anonymization even require the combination of several cryptographic protocols. These differences and the complexity of the cryptographic protocols hinder the deployment of these mechanisms for practical applications.

We have defined and unified the concepts and features of privacy-preserving attribute-based credentials (Privacy-ABCs), provide a language framework in XML schema, and give a formal semantics to describe the effects of the transactions in a privacy-friendly authentication system using Privacy-ABCs. Existing realizations of Privacy-ABCs include U-Prove, Identity Mixer, group signature schemes, and direct anonymous attestation (DAA).

This Privacy-Preserving Attribute-Based Credential Engine enables application developers to use Privacy-ABCs with all their features without having to consider the specifics of the underlying cryptographic algorithms—similar to as they do today for digital signatures, where they do not need to worry about the particulars of the RSA and DSA algorithms either.


## What this code provides ##

We here provide a number of core components for authentication with privacy-preserving attribute-based credentials. These core components deal with the policy language that specifies the authentication requirements, a user interface that allows user to select 
which credentials they want to use to satisfy the authentication policy and then 
some components to generate and verify authentication tokens. 

Building a full-fledged authentication and authorization solution requires a number of additional components such as credential storage or key management. We provide basic implementations of such components and of example application as well. While these components could be useful as well, you might have to replace them with your own ones to
integrate the core components into your application.

Finally, we do not provide that cryptography that generates the cryptographic values in the authentication token. However, our engine is designed to be used with Identity Mixer and U-Prove. So all you need to do is to download either U-Prove and/or [IBM Identity Mixer](http://prime.inf.tu-dresden.de/idemix) (Version 2.3.40 or later) separately (some of the the features will only work if Identity Mixer is installed).
For more information about the U-Prove SDK, please contact uprove@microsoft.com.

For more details about the components and how to integrate them into an application we refer to the [Architecture](wiki/Architecture) page.

## Further Explanation ##

[Concepts and Features](wiki/Concepts-and-Features) | 
[Architecture](wiki/Architecture) | 
[Integration](wiki/Integrating the ABC-Engine) |
[Integration using web servies](wiki/Creating-an-ABC-system-using-web-services)


## Further Resources ##

 -  [Technical report describing the language framework](http://domino.research.ibm.com/library/cyberdig.nsf/papers/8B0237BC54F97E64852579E9002DCA02/$File/rz3818.pdf)
 - [Architecture for developers](https://abc4trust.eu/download/ABC4Trust-H2.1-Architecture-for-Developers.pdf)
 - [Schema of the Policy Language](https://abc4trust.eu/download/xml/ABC4Trust_schema_H2.1.xsd)

## Thanks ##

The  [architecture](https://github.com/p2abcengine/p2abcengine/wiki/Architecture) and the specification of the p2abcengine have been done as part of the [ABC4Trust](https://www.abc4trust.eu) project.  

The code and documentation available here is by [Alexandra Institute](http://www.alexandra.dk/), [Miracle](https://http://www.miracleas.dk), and [IBM Research-Zurich](http://www.zurich.ibm.com) with support from the [ABC4Trust](https://www.abc4trust.eu), [FI-ware](https://www.fi-ware.eu),  [FutureID](https://www.futureid.eu),
and [PrimeLife](http://www.primelife.eu) projects.
