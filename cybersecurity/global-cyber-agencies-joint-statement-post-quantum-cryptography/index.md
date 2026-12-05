# Global Cyber Agencies Issue Joint Timeline for Post-Quantum Migration

> International security agencies have released a coordinated directive urging infrastructure operators to retire classic public-key encryption before 2030.

By InnotechInsider Staff · Cybersecurity · Dec 3, 2026
Canonical URL: https://innotechinsider.com/cybersecurity/global-cyber-agencies-joint-statement-post-quantum-cryptography/

> **TL;DR** Cybersecurity authorities across the Five Eyes and partner nations have issued a unified roadmap mandating the phased retirement of RSA and elliptic-curve cryptography to mitigate quantum interception threats.

A coalition of international cybersecurity authorities—including the U.S. Cybersecurity and Infrastructure Security Agency (CISA), the National Security Agency (NSA), the UK’s National Cyber Security Centre (NCSC), and allied cyber defense directorates across Europe and the Pacific—has released a coordinated operational advisory setting strict transition milestones to post-quantum cryptography (PQC).

The joint guidance moves the global cryptographic transition from theoretical planning into audited compliance. Operating on intelligence assessments regarding "Harvest Now, Decrypt Later" (HNDL) operations, the agencies are instructing both government contractors and commercial critical infrastructure operators to eliminate legacy public-key algorithms from high-assurance systems well before the end of the decade.

## The Threat Model: Store Today, Decrypt Tomorrow

Public-key cryptography underpins modern digital communication. Algorithms like RSA, Diffie-Hellman, and Elliptic Curve Cryptography (ECC) protect everything from TLS sessions on the public internet to root certificates embedded inside firmware. They rely on mathematical problems—specifically integer factorization and discrete logarithms—that classical computers cannot solve in practical timeframes.

Shor’s algorithm, published in 1994, demonstrated that a cryptographically relevant quantum computer (CRQC) running on fault-tolerant qubits could solve these underlying problems in hours. While commercial quantum hardware remains constrained by noise and error-correction overhead, state-sponsored adversaries have spent years intercepting and archiving encrypted traffic streams. Data with long shelf lives—such as diplomatic cables, defense trade secrets, biometric records, and critical infrastructure control telemetry—remains vulnerable to retroactive decryption once scalable quantum machines come online.

![network engineer inspects fiber optic cabling in server room](https://images.unsplash.com/photo-1680992046615-065f58bcb4d8?ixid=M3w5MDk5NzB8MHwxfHNlYXJjaHwxfHxuZXR3b3JrJTIwZW5naW5lZXIlMjBpbnNwZWN0cyUyMGZpYmVyJTIwb3B0aWMlMjBjYWJsaW5nJTIwaW4lMjBzZXJ2ZXIlMjByb29tfGVufDB8MHx8fDE3OTYyODc4MDZ8MA&ixlib=rb-4.1.0 "network engineer inspects fiber optic cabling in server room — Photo by Tyler on Unsplash")

Recent guidance builds directly upon the [National Institute of Standards and Technology (NIST)](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards) finalization of primary standards:
* **FIPS 203 (ML-KEM):** Derived from CRYSTALS-Kyber, serving as the standard for general encryption and key encapsulation.
* **FIPS 204 (ML-DSA):** Derived from CRYSTALS-Dilithium, serving as the primary post-quantum digital signature standard.
* **FIPS 205 (SLH-DSA):** Derived from SPHINCS+, offering a stateless, hash-based digital signature backup relying on alternative mathematical assumptions.

With standards formalized and initial reference implementations verified against side-channel vulnerabilities, national security agencies are eliminating ambiguity regarding deployment schedules for enterprise [data security](/data-security/) architectures.

## Mandated Milestones and Deprecation Schedules

The joint declaration establishes a tiered operational timetable, categorizing assets by risk profile and data longevity requirements. Systems handling classified or sensitive commercial intellectual property face aggressive phaseouts.

| Target Phase | Target Year | Mandatory Cryptographic Actions |
| :--- | :--- | :--- |
| **Phase 1: Discovery & Inventory** | Ongoing | Complete automated discovery of all cryptographic assets; identify all instances of asymmetric keys and hardcoded certificates. |
| **Phase 2: Hybrid Key Exchange** | 2027 | Implement hybrid post-quantum TLS handshakes (combining classic ECDH with ML-KEM) across all edge routers and load balancers. |
| **Phase 3: Digital Signatures** | 2028 | Begin signing code, firmware updates, and mutual TLS infrastructure with ML-DSA or SLH-DSA; deprecate SHA-1- and RSA-based PKI roots. |
| **Phase 4: Complete Deprecation** | 2030–2033 | Complete transition to pure PQC across all critical infrastructure networks; disable legacy non-quantum fallback modes entirely. |

The most immediate operational pressure falls on transport layer deployments. Systems communicating across untrusted public networks must adopt hybrid key exchange configurations immediately. Hybrid mechanisms combine a traditional algorithm (such as X25519) with a post-quantum algorithm (such as ML-KEM-768). If the post-quantum implementation contains an undiscovered mathematical or implementation flaw, the classical component provides a baseline floor of security; if an adversary deploys a quantum decryptor, the post-quantum component protects the session.

![laboratory interior with dilution refrigerator for quantum computing hardware](https://images.unsplash.com/photo-1594182878770-c05ece34b1f2?ixid=M3w5MDk5NzB8MHwxfHNlYXJjaHwxfHxsYWJvcmF0b3J5JTIwaW50ZXJpb3IlMjB3aXRoJTIwZGlsdXRpb24lMjByZWZyaWdlcmF0b3IlMjBmb3IlMjBxdWFudHVtJTIwY29tcHV0aW5nJTIwaGFyZHdhcmV8ZW58MHwwfHx8MTc5NjI4NzgwNnww&ixlib=rb-4.1.0 "laboratory interior with dilution refrigerator for quantum computing hardware — Photo by National Asian Culture Center on Unsplash")

## Engineering Bottlenecks and Cryptographic Agility

Moving an entire enterprise stack away from RSA-2048 is not a simple drop-in replacement. Post-quantum algorithms introduce drastic shifts in key sizes, signature lengths, and memory footprints that expose hidden assumptions throughout legacy software stacks.

For example, an RSA-2048 public key requires 256 bytes, and an ECDSA P-256 key needs just 64 bytes. In contrast, an ML-KEM-768 public key spans 1,184 bytes, with a ciphertext of 1,088 bytes. For digital signatures, the disparity is starker: ML-DSA-65 generates signatures measuring 3,293 bytes, roughly 50 times larger than ECDSA.

These footprint expansions produce immediate technical hurdles:
1. **Network Packet Fragmentation:** Larger handshake signatures and keys push TLS initial handshakes past standard Maximum Transmission Unit (MTU) thresholds, forcing multi-packet handshakes that degrade latency and trip up poorly configured middleboxes.
2. **Embedded Hardware Constraints:** Internet-of-Things (IoT) microcontrollers, automotive ECUs, and smart cards lack the RAM required to process lattice-based polynomial multiplications without significant hardware acceleration updates.
3. **Firmware Rollbacks:** Secure boot sequences require public keys embedded directly into read-only silicon. Devices deployed in field environments without crypto-agile bootloaders cannot easily accommodate ML-DSA certificate chains.

Organizations handling complex technical transformations within [biz it](/biz-it/) environments must treat cryptographic agility—the architectural ability to swap out signature and encryption primitives without refactoring underlying business logic—as an operational baseline.

Federal agencies pointed to the [CISA Post-Quantum Cryptography Initiative](https://www.cisa.gov/quantum) as the clearinghouse for migration playbooks, warning that systems incapable of modular cryptographic upgrades will quickly fail automated procurement screening.

## The Cost of Inaction

The joint statement signals an inflection point for enterprise risk management. Regulators in banking, healthcare, and telecommunications will align compliance audits with these agency deadlines. Organizations that treat post-quantum transition as a distant problem risk unbudgeted retrofits, interoperability failures when partner networks enforce PQC-only handshakes, and exposure to historical data theft that no patch can undo.
