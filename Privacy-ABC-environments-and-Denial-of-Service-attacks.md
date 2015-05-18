## Privacy-ABC environments and Denial of Service attacks.

A privacy-ABC environment is different from other identity systems (SAML, OpenID Connect, or OAuth based) in which the entity vouching for the identity needs to be online during all usages of identities. In most use cases of p-ABC the different entities will be connected to the Internet and therefore vulnerable for denial of service attacks. The threat is, however, significantly lowered as the setup, does not rely on a single IdP entity being constantly online. Here we take a look at each of the entities and at what the implications are if the entity is put offline by a DoS attack. This will help when designing the operational security of the system. 

The different entities are the User, the Issuer, the Verifier, the Revocation Authority, and the Inspector. The User is irrelevant in this context, so we will only look at the other four, and what will happen to the overall system if one of them are taken out by a DoS attack. In addition, we also look at what the implications are, if the host serving the global parameters for the system is offline. 

### The Issuer
New credentials cannot be issued, if the Issuer is inaccessible; however, the users can continue to use their old credentials. This is like if the Certificate Authority is inaccessible in a PKI setup. Users with credentials can still use these without any implications, so for most use cases a DoS attack on the issuer only affects a very limited number of users. 

### Host of System Parameters and Credential Specifications
When setting up a new Issuer, Verifier, Revocation Authority or Inspector, the system parameters are needed. When issuing credentials, the credential specification is needed. The system parameters and the credential specification are both XML documents hosted on some server, where the different entities can access them. If this server is offline, new Issuers, Verifiers, Revocation Authorities, and Inspectors cannot be set up, and there might be problems with issuing new credentials as the User needs the credential specification is needed. As both the system parameters and the credential specification are simple static XML documents, it is very easy to host these on several servers or to do similar precautions to avoid DoS attacks. 

### Verifier
If a Verifier is taken offline by a DoS attack, it is only this one verifier that is affected; all other parts of the system will work. 

### Inspector
If an Inspector is taken offline by a DoS attack, the Verifiers using this Inspector cannot get any tokens inspected. However the rest of the system is working, ie. the Users can still produce presentation tokens containing inspectable attributes. The verifier can store the presentation tokens and get them inspected at a later time when the inspector is back online. 

### Revocation Authority 
The most critical part regarding DoS attacks will often be the Revocation Authority. The implications, however, depends on the use case and the setup. Obviously a revocation handle can not be revoked if the revocation authority is unreachable, however other parts of the Privacy-ABCs can be used without revocation enabled or in different settings with revocation.
 
If revocation is included, then the Issuer needs to get new revocation handles for each new credential being issued. If the Revocation Authority is offline, this is not possible. Revocation handles can however be given in batches to the Issuers, which will circumvent this problem. This is also preferred for performance and will make it harder for the (potentially malicious) revocation authority to figure out when a credential with a specific revocation handle is being issued. 

The most critical problem is most often the verification process, as it is most likely the process happening most often. This process can potentially be obstructed if the revocation authority is offline. 

**No revocation:** If the credential does not use revocation, the revocation authority does not exists and cannot be attacked. 

**Verifiers require updated revocation information:** If the Verifiers require the Users to acquire updated revocation information for each verification, then the revocation authority must be online for a verification to be possible.

**Revocation Information updated in intervals:** If the Verifier just requires that the revocation information is updated in larger intervals, say once a day or so, users that have revocation information updated to the current interval, will not be affected by an unavailable revocation authority. Users which have outdated revocation information will be unable to compute a valid presentation token however. 

For both performance and privacy reasons, it is preferred to require that revocation information is updated in intervals (in many cases daily).