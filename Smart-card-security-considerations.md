The purpose of the ABC4Trust Smart Card Reference Implementation was to focus on the smart card
application at a functional level, but developing an actual smart card product based on our embedded
application requires addressing additional issues. These issues are classical in the smart card industry in
the sense that they are common to a wide range of smart card products (bank cards, e-passports), well
understood by the R&D of smart card manufacturers and can be addressed efficiently with the
appropriate level of expertise. Below we provide a guide to some of the different security topics a
product development process would typically face:

###Key lengths
Refer to the ENISA or ECRYPT II key sizes documents or any cryptographic referential (BSI, NIST,
ANSSI) for guidance. Note that smart cards have limited computational power, and developers should
take this into account when choosing security level, and also when designing the UI, making sure that
the user is presented with an informative message while waiting for smart card computations to finish.
A general guide on security and key length can also be found in section 2.2 of “D3.2 Guidance on
Selection and Complementarity of ABC Protocols” 1

###Random number generators
Either make use of an AIS31 or FIPS-certified True Random Number Generator if the hardware
architecture provides one, or implement an approved Deterministic Random Bit Generator from e.g.
ISO/IEC 18031 otherwise.

###Secure communications
Communications between the terminal (i.e. the ABCE) and the card can rely on the ISO 7816 secure
messaging mechanism for APDUs. Alternately, a secure channel can be created on top of standard
APDUs. A proper way to do this in contact transactions is by using the PIN as a password in a PAKE
scheme (Password Authenticated Key Establishment) such as PACE v2 (used in ePassports).

###Tamper-resistance
Smart cards are subject to a wide range of side-channel attacks and fault-based attacks. Over the years,
however, a number of efficient countermeasures have been devised to mitigate or even completely
eliminate this risk in practice. Although the ABC4Trust Card Lite application does not implement any
of these (the device private key may therefore be compromised by a simple SPA attack) as it was
judged out of scope, it is rather easy to adapt existing randomization techniques to the cryptographic
operations performed in the card: indeed modular exponentiations are easily protected by all sorts of
randomization techniques, against both side-channel or invasive attackers.

###Conclusion
Overall, there is no doubt that industrial know-how on embedded security can address the
points that were left unaddressed by the ABC4Trust SC reference implementation.